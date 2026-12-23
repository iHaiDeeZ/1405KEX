# MERIDIAN v157 loader, static progress and automatic freshness

## Final behavior (v157)

- Unique loader identity: `MERIDIAN // PS4 14.05 // ROOT LOADER` with a diamond monogram and terminal frame.
- **One button only:** `ROOT (uid=0) // LOAD`.
- **No visible technical notes or diagnostic panels.** Raw reports go to the host `results.log`; `#out` is a hidden sink.
- **Static during the run:** no CSS animations/transitions and no loader DOM writes occur from chain start until a terminal result. This is deliberate: DOM/layout activity in the 0x200/UMA/KQ window is a known perturbation.
- Eight plain-language rows (all eight exist from load): memory reclaimed, read access ready, address map ready, kernel link ready, kernel state repaired, root identity set, root verified, sandbox cleared.
- Rows resolve at the terminal result: loaded stages green `[x]`, failed stage red `[!]`, unfilled rows gray `[ ]`; header `READY` -> `LOADING` -> `LOADED` or `FAILED` (or `CHECK`/`LOCKED`).
- Failure mapping: chain stops mark the relevant stage red (`memory` stage1, `read` stages2-6, `map` stage7/cellscan) with earlier stages green; root failure marks `kernel`/`repair`/`identity`/`sandbox` as indicated and prior chain stages green.

## Why static

An earlier live-update loader (`v155`) had CSS scan/blink animations and loader DOM updates on every log/report. Trial audit:

| Build | Chain runs | CHAIN-DONE | Root starts | Root OK | Crash/no result |
|---|---:|---:|---:|---:|---:|
| env150/151 (old UI) | 20 | 6 | 6 | 1 | 4 (+1 fail) |
| env153 (old UI) | 3 | 1 | 1 | 1 | 0 |
| env154 (old UI) | 7 | 3 | 1 | 1 | 0 |
| env155 live-update loader | 22 | 3 | 3 | 0 | 3 |
| env157 static loader | 3 | 1 | 1 | 1 | 0 |

v155 root attempts produced App Crashes at 20:13:08 and 20:14:40 and a WebProcess restart/console boot around 20:16. v157 removed the animations and all run-time loader DOM writes; its first live test at 20:23:41 reached root (`mxyz315m-q65gno7ws4`, `uid=0 euid=0 pid=66`, `sandbox585=0`) with no crash.

## Automatic freshness check (no clear button)

- On page load the page reads `sessionStorage["meridianSession"]`.
- Marker absent (new browser session): sets the marker, automatically removes stale `cveUrefGroupLocked` / `cveUrefRooted` flags and stale arm/run tokens; button enabled with `READY` / `Fresh session.`.
- Marker present (same browser session): stale locks are not cleared. With a lock, the page shows `LOCKED`, disables the button, and says `Session already used. Fully close and reopen the browser.` There is no clear button.
- Auto-retry trials 2/3 inside a group are allowed via `retry=`; after root/stops, fully close/reopen the browser.
- Freshness is session-scoped; do not open a second tab into a dirty browser process.

## Verification

- Loader state machine + freshness tested headlessly: success, stage1/stage2 failures, KQ failure, sandbox warning, sandbox pending, quiet-window (no state change before ROOT OK), quiet failure, fresh-session stale-lock clear, same-session lock, chain launch, auto-retry.
- **Live validation:** v157 run `mxyz315m-q65gno7ws4` at 2026-12-22 20:23:41 local reached `ROOT OK` with live `OOB SYS585 sandboxed=0` and `sandbox585=0`. v155 is superseded.
