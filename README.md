# PS4 14.05 WebKit UAF -> kernel R/W -> root - disclosure package

**Prepared:** 2026-12-22  
**Firmware tested:** PS4 14.05  
**Package:** `disclosure_1405_root_2026-12-22` (v157)  
**Loader identity:** MERIDIAN (root-only, static during run)  
**Internal chain:** UREF2 (not an assigned CVE)  
**Handling:** Private responsible-disclosure material. Do not publish or redistribute until coordinated with the vendor/program.

## Key results

The final MERIDIAN loader (v157) run on 2026-12-22 at 20:23 local (`mxyz315m-q65gno7ws4`) reached:

```text
CHAIN-DONE ... (7 live 3264-AB graphs)
OOB KQ KARW R/W ok=1 -> KQ REPAIR ok=1 -> JAILBREAK ok=1 -> KQ RESTORED
OOB SYS585 sandboxed=0 raw=0 sys253=0
OOB ROOT uid=0 euid=0 pid=66 sb585=0 sb253=0 jail=1 kqClosed=1 ok=1
ROOT OK ... sandbox585=0 ... (NOT sandboxed at sys585)
```

The earlier env153 root run (`mxyxhlz3`, 19:39, `pid=68`) and env154 run (`mxyxsxd1`, 19:47, `pid=73`, live `sb585=0`) show the same end-to-end root result. The chain is: WebKit `FontCascadeFonts` UAF -> controlled string/ArrayBuffer corruption and native helpers -> kernel route `RTM_GET` OOB read and kqueue/fake-fd consumer -> kernel read/write -> credential/root-directory patch -> root.

HEN and GoldHEN loading are **out of scope** and excluded. HEN/GoldHEN loaders and payloads are not present, and the HEN shellcode module is replaced by an inert stub. Root mode never executes HEN.

## Loader (final v157)

- One button only: `ROOT (uid=0) // LOAD` (up to three chain trials per click).
- Eight plain-language stage rows: memory reclaimed, read access ready, address map ready, kernel link ready, kernel state repaired, root identity set, root verified, sandbox cleared.
- **Static during the run:** all CSS animations/transitions and all loader DOM updates are disabled from chain start until a terminal result. Rows resolve at the end: loaded stages turn green (`[x]`), failed stages turn red (`[!]`), unfilled rows stay gray (`[ ]`); the header ends `LOADED` or `FAILED`.
- No technical notes or visible diagnostic panels. Raw reports go to the host `results.log`; `#out` is a hidden sink.
- Automatic freshness check on load: a new browser session clears stale locks and enables the button; a reused session stays `LOCKED` and asks for a full browser close/reopen. There is no clear button.

The static-loader behavior was chosen after a trial audit: an earlier live-update loader (v155) correlated with a chain/root regression (3/22 chain-done, 0/3 root, two WebProcess App Crashes). v157's first root test succeeded. See `evidence/trial-audit-v155-v157.md` and `evidence/loader-ui.md`.

## Trial audit

| Build | Chain runs | CHAIN-DONE | Root starts | Root OK | Crash/no result |
|---|---:|---:|---:|---:|---:|
| env150/151 (old UI) | 20 | 6 | 6 | 1 | 4 (+1 root fail) |
| env153 (old UI) | 3 | 1 | 1 | 1 | 0 |
| env154 (old UI) | 7 | 3 | 1 | 1 | 0 |
| env155 live-update loader | 22 | 3 | 3 | 0 | 3 |
| env157 static loader | 3 | 1 | 1 | 1 | 0 |

All-time root starts: 13; root successes: 5 including v157. The sample is small; the exploit remains stochastic and requires a fresh browser process per group.

## Package contents

- `REPORT.md` — full technical report and remediation.
- `HACKERONE_SUBMISSION_DRAFT.md` — concise submission draft (not submitted).
- `evidence/root-success-mxyz315m.txt` — selected lines from the 20:23 v157 loader root run.
- `evidence/root-success-mxyxhlz3.txt` — selected lines from the 19:39 root run.
- `evidence/sys585-is_in_sandbox.md` — handler/stub analysis and live results.
- `evidence/root-kq-reliability.md`, `evidence/trial-audit-v155-v157.md` — reliability and loader regression audit.
- `evidence/loader-ui.md`, `evidence/chain-stage-summary.md`, `evidence/tested-environment.md`.
- `poc/` — root-only PoC source (MERIDIAN v157), test font, logging host; see `poc/README.md`.
- `MANIFEST.json`, `SANITIZATION.md`, `VERIFICATION.md`, `EXCLUDED_FILES.md`.

## Reproduction

See `poc/README.md`. One button, root-only; the loader stays static during the run and resolves at the result. After any result, fully close/reopen the browser before another run.

## Status and caveats

- Root success is live-confirmed with the final v157 loader; sys585 returned 0 live (19:47 and 20:23 runs).
- The MERIDIAN v157 loader and auto-freshness behavior are live-tested on the 20:23 run (and headless tests); the v155 live-update variant was removed after the regression audit.
- One firmware, one clean v157 root run, and two earlier clean root runs (env153/env154) are documented; no vendor confirmation or CVE assignment.
- HEN work was deferred; this is the pre-HEN snapshot.
