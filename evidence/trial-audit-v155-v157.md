# Trial audit: loader v155 regression vs v157 fix

All unique chain runs and root starts in the 2026-12-22 results log, grouped by build era. A "chain run" is an attempt that started Stage 1; a "root start" reached `OOB LOAD dry=0 root=1`.

| Build | Chain runs | CHAIN-DONE | Root starts | Root OK | Root fail | Crash / no result |
|---|---:|---:|---:|---:|---:|---:|
| env150/151 (old UI) | 20 | 6 | 6 | 1 | 1 | 4 |
| env153 (old UI) | 3 | 1 | 1 | 1 | 0 | 0 |
| env154 (old UI) | 7 | 3 | 1 | 1 | 0 | 0 |
| env155 MERIDIAN (live-update loader) | 22 | 3 | 3 | 0 | 0 | 3 |
| env157 MERIDIAN (static loader, first root test) | 3 | 1 | 1 | 1 | 0 | 0 |

All-time root starts in the log: **13**; root successes: **4** (18:42, 19:10, 19:39, 19:47) before the v157 run; with v157, 5.

## Findings

- The v155 loader coincided with a clear regression: chain-done rate fell to 3/22 (13.6%) from 10/30 (33%) across env150-154; Stage 1 failures were 9/22 on v155 versus 1/7 on env154 and 1/20 on env150/151.
- v155 root: 3 chain-done runs reached `OOB LOAD dry=0 root=1`; all 3 produced no root result:
  - 20:13:08 App Crash PID=0x45 reason=0xb;
  - 20:14:40 App Crash PID=0x5a reason=0xb;
  - 20:15:06 attempt produced no result; WebProcess restarted and the console booted around 20:16.
- No kernel `Fatal trap` occurred in the v155 window; these were WebProcess crashes/browser restarts.
- The old env153/env154 clean root runs were 2/2; env150/151 included the earlier OOM and panics (4 crash/no-result of 6 root starts).

## Cause and fix

v155 added live loader DOM updates on every chain log and env report plus CSS scan/blink animations. That added DOM/layout activity during the chain and inside the cooldown/UMA/KQ 0x200 window — the class of perturbation already known to break this exploit. v157 removes all CSS animations/transitions and freezes the loader for the entire run: no loader DOM writes occur from chain start until a terminal chain-stop or root result. Headless tests confirmed no loader state changes during the quiet window.

v157's first live test (20:23, `mxyz315m`) succeeded: 3 chain runs (two stage-1 stops, one CHAIN-DONE), then `ROOT OK uid=0 euid=0 pid=66 ... sandbox585=0`. The sample is small; this demonstrates the regression is removed in this run, not a statistical guarantee.
