# Sanitization and source transformations

Generated: 2026-12-22T20:25:46  
Package: `disclosure_1405_root_2026-12-22` (v157)  
Firmware: PS4 14.05 root-only chain (UREF2); MERIDIAN v157 static loader; env155 code / oob106

## Summary

- No private keys, tokens, passwords, credentials, or personal data were found in the retained source/evidence.
- Private LAN/console addresses were replaced with TEST-NET-1 placeholders in the packaged PoC.
- Local workstation paths were removed from reports/evidence; source files are referenced relative to the package.
- Raw runtime logs and firmware/kernel binaries were excluded; only selected sanitized evidence excerpts are included.
- HEN/GoldHEN assets are excluded; the HEN shellcode module is replaced by an inert stub.
- The visible index page is the MERIDIAN v157 loader: one button, eight plain-language static rows, minimal status; no CSS animations/transitions, no loader DOM updates during runs, no visible diagnostic panels/trace/clear buttons. Raw reports go to the host log and a hidden `#out` sink.
- The earlier v155 live-update loader is preserved only as the archived `...-v155.zip`; the package source is v157.

## Source files

| File | Package path | Transformation | SHA-256 (workspace source) | SHA-256 (packaged) |
|---|---|---|---|---|
| `index.html` | `poc/index.html` | Private LAN address -> TEST-NET; MERIDIAN v157 loader (one button, static run-time DOM, automatic session freshness, quiet KQ window); technical notes/trace/clear/diagnostics removed; asset path `/meridian/`; comments scrubbed; stage/KQ logic otherwise unchanged. | `acb832aa5af8fd37b84921f84143ba5af748032a28756e95929073e60b06463f` | `c079258fc54cbbe17394880e5b998f9b3b7f1f84e233b0819e67aeff09f8b703` |
| `meridian/meridian1405.js` | `poc/meridian/meridian1405.js` | Private LAN address -> TEST-NET; legacy project-name comments removed; loader notification added; old technical progress banner suppressed when the MERIDIAN loader is present; no root/KQ logic changes. | `ac77239da55f217ca7de12595702ffc2112e568d0287245a957662aa95fe5b02` | `bfab83388cf185214995455ee6a79a1818cba03624dd044271ab345df6807d85` |
| `fuzz/routeoob1405.js` | `poc/fuzz/routeoob1405.js` | Copied unchanged; includes the sys585/253 post-root probe. | `d44c26758eab4790d38ff059b72f43ebadba36c00bb30cdbe9b6a9088384fe43` | `d44c26758eab4790d38ff059b72f43ebadba36c00bb30cdbe9b6a9088384fe43` |
| `fuzz/hen1405_sc.js` | `poc/fuzz/hen1405_sc.js` | **Replaced by an inert stub.** Real HEN ring-0 shellcode excluded (HEN out of scope); root mode only needs the import names to load. | `06ba102d6510fa2b8d11119e1a5082087107eeb50a1619e90bb04b9b5edb4bb8` | `09313718d9900b72b42d679e5a58aa478d4d79e76f54c8cce7fe7327089cebf9` |
| `meridian/fonts/test.ttf` | `poc/meridian/fonts/test.ttf` | Copied as-is (test font for the Stage 7 face). | `edfbd22a3d088fc2f5d7c79b8c9c732df6dc878a60f0a80be0f92a3c7a634404` | `edfbd22a3d088fc2f5d7c79b8c9c732df6dc878a60f0a80be0f92a3c7a634404` |

`poc/serve.py` is a sanitized logging host derived from the research host: serves the package, records `/result` beacons to `results.log`, and implements `/hang`. It has no hard-coded LAN address.

## Version and live evidence

- Root evidence runs in this package:
  - 19:39 env153 (`mxyxhlz3`), pid=68;
  - 19:47 env154 (`mxyxsxd1`), pid=73, live `sb585=0`;
  - 20:23 MERIDIAN v157 (`mxyz315m`), pid=66, live `sb585=0` (final loader validation).
- sys585 live = 0 (19:47 and 20:23).
- The v155 live-update loader was removed after a trial audit showed a regression (3/22 chain-done, 0/3 root, two WebProcess App Crashes); v157 is static during runs and its first live root test succeeded. The sample is small; the exploit remains stochastic.
- HEN/GoldHEN loaders/payloads and HEN loading were not exercised.

## Freshness/session note

The one-button page checks a `sessionStorage` marker automatically on load. A new browser session clears stale group/root locks and enables the button; a reused session stays `LOCKED` with a restart message. There is no manual clear button. Freshness is session-scoped; fully close/reopen the browser between groups and do not open a second tab into a dirty browser process.

## Internal identifiers

`CVE-UREF2` in raw log lines is an internal research prefix, not an assigned CVE. The report uses `UREF2` as the chain identifier.
