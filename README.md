# Arakoo Chromium Canary — `dhirendra1729`

- **Loom Video:** [https://www.loom.com/share/2ab8379099704ce68ec35b2a95e44088](https://www.loom.com/share/2ab8379099704ce68ec35b2a95e44088) *(Anyone with the link can view)*
- **Base Commit ID:** `7ac840241c9ae41060d9008b6269545467b7567a`
- **Target Built:** `chrome` (`out\Default\chrome.exe`, component build)
- **OS and RAM:** Windows 11, 16 GB RAM (+Arch Linux)
- **AI Tool Used:** Antigravity
- **Sub-agents Used:**
  - **Browser Process Researcher** (`research` sub-agent, conversation `cf8f656b-0671-4aaa-bf5b-eed8a202b77a`) — inspected `content/browser/service_host/utility_process_host.cc` and `utility_process_host.h`
  - **Network Service Researcher** (`research` sub-agent, conversation `bf910e4c-b728-4cf1-b457-335fe166d7d2`) — inspected `services/network/url_loader_util.cc`, `url_loader_util.h`, `DEPS`, and `BUILD.gn`
  - **Blink Console Researcher** (`research` sub-agent, conversation `e6c8cf4a-e7cd-4cac-a6da-0b7888129332`) — inspected `third_party/blink/renderer/core/frame/frame_console.cc`, `frame_console.h`, `DEPS`, and mojom/WTF types

## Architecture Notes

- **Feature A (`--inject-candidate-id=<value>` -> `X-Candidate-Canary: <value>`):**
  Runs in the **Network Service** process, set up by the **browser process** copying the switch through the command line:
  1. In `content/browser/service_host/utility_process_host.cc` (`UtilityProcessHost::StartProcess`, under `#if BUILDFLAG(IS_WIN)`), when `options_.metrics_name_ == network::mojom::NetworkService::Name_`, the browser process copies `"inject-candidate-id"` from `browser_command_line` onto the Network Service child process command line.
  2. In `services/network/url_loader_util.cc` (`ConfigureUrlRequest`), for HTTP/HTTPS URLs, the Network Service reads `base::CommandLine::ForCurrentProcess()->GetSwitchValueASCII("inject-candidate-id")` and, when non-empty, sets `X-Candidate-Canary` on `url_request` via `SetExtraRequestHeaderByName(..., true)`.

- **Feature B (`console.warn("canary-ping")` -> `[CANARY_ACK]`):**
  Runs in the **Blink renderer** process:
  1. In `third_party/blink/renderer/core/frame/frame_console.cc` (at the start of `FrameConsole::ReportMessageToClient`), when `source == mojom::blink::ConsoleMessageSource::kConsoleApi`, `level == mojom::blink::ConsoleMessageLevel::kWarning`, and `message == "canary-ping"`, Blink emits:
     `LOG(WARNING) << "[CANARY_ACK] Verified build for dhirendra1729 at " << base::TimeTicks::Now();`

## Build & Verification Summary

- Build command: `autoninja -j 8 -C out\Default chrome`
- Patch diff: 3 `.cc` files changed, 24 insertions(+), 0 deletions(-), 0 `.h` edits (`candidate_canary.patch`).
- Verified end-to-end against `https://httpbin.org/headers`, `https://httpbin.org/redirect/1`, `console.warn("hello")` (no `[CANARY_ACK]`), `console.warn("canary-ping")` (`[CANARY_ACK]` logged once), and a fresh profile without `--inject-candidate-id` (`X-Candidate-Canary` absent).
  *(Note: On this Windows 11 component build, `fieldtrial_testing_config.json` enables `NetworkServiceSandbox` by default; if the LPAC Network Service hits delay-load `0xc06d007e` on `ole32.dll` during local testing, launch with `--disable-features=NetworkServiceSandbox` while keeping all sandboxes and multi-process mode enabled.)*
