# Browser Privacy Check

A lightweight, client-side browser privacy scanner. No dependencies, no tracking, no server — everything runs directly in your browser.

## Features

- **Browser & Hardware** — detects exposed user agent, screen resolution, timezone, and battery status
- **Tracking Protection** — checks Do Not Track, Global Privacy Control, and cookie settings
- **Ad blocker detection** — verifies whether an ad blocker is active
- **Fingerprinting** — tests canvas fingerprinting readability and WebGL/GPU exposure
- **WebRTC IP Leak** — detects whether WebRTC is leaking your real IP address
- Privacy score with per-category breakdown and actionable recommendations
- Zero dependencies — no frameworks, no external scripts, no Font Awesome

## Privacy

All tests run locally in your browser. No data is collected, transmitted, or stored. The only network activity is the WebRTC STUN request used to detect IP leaks — this is the test itself, not a data submission.

No cookies. No analytics. No data collection of any kind.

## Usage

Download `browser-tool.html` and open it in any modern browser. No build step, no install, no server required.

```bash
git clone https://github.com/privacy-tools-web/browser-privacy-check.git
open browser-privacy-check/browser-tool.html
```

## Live Version

Available at [pc-privacytools.org/tools/browser-tool/](https://pc-privacytools.org/tools/browser-tool/)

## License

MIT — free to use, modify, and distribute.

---
