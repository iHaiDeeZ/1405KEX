# Root/KQ reliability, OOM, and panic findings

## Observed sequence (2026-12-22, local console)

| Time | Run | Result |
|---|---|---|
| 19:10 | `mxywh6tb` | Clean root success; TRIM had 7 live 3264-AB graphs (`absBytes=2924544`). |
| 19:12 | `mxywjqde` | Auto trial 2 reached `S6-BASE` then App Crash PID=0x42 reason=0xb (OOM notice); run was in the already-rooted WebProcess. |
| 19:14 | `mxywlnjo` | Reached KQ REPAIR/KARW after root; then `Fatal trap 12: page fault while in kernel mode`. |
| 19:17 | `mxywq5mz` | Reached CHAIN-DONE and root start; then `Fatal trap 12`. |
| 19:30:04 | `mxyx6ekp` | Chain + setup succeeded; traced UMA failed attempts 1-5 (`validation mismatch` / `map duplicate`), App Crash during attempt 6. TRIM 6 graphs. |
| 19:30:34 | `mxyx71rq` | Chain + setup + root exact start; App Crash 19:30:56. TRIM 6 graphs. |
| 19:31:06 | `mxyx7pwa` | Chain + setup + root exact start; `Fatal trap 12` 19:31:25. TRIM 6 graphs. |
| 19:39 | `mxyxhlz3` | Clean root success after env153 fixes; TRIM 7 graphs; `uid=0 euid=0 pid=68`. |

Earlier stage statistics (27 post-env150 runs): Stage 1 accepted attempt 0/1 -> Stage 3 hit 100%; attempt 2 -> 83%; attempt 4 -> 60%; odd fallback -> 0/3.

## Interpretation

- **Rooted-process reuse:** after the 19:10 root success, later runs reused a WebProcess whose credentials, prison, and root directories had been modified. Those reruns produced OOM, stage failures, and KQ panic. The 19:12 OOM was auto trial 2 in that process; the 19:14/19:17 panics were KQ reruns.
- **KQ allocator state:** all clean root successes reached TRIM with seven live 3264-AB graphs; all clean env151 root failures reached TRIM with six after the accepted Stage 1 graph was disposed. The KQ/UMA placement is sensitive to that heap state.
- **Pre-KQ localStorage write:** env151 wrote `cveUrefRooted` to localStorage immediately before exact UMA/KQ. localStorage writes in that window are a known 0x200 perturbation; the clean 19:30-19:31 failures (six graphs plus this write) included UMA validation failures and root-phase crashes.
- **Chain-only vs root:** the chain was stable enough to reach CHAIN-DONE + SETUP-OK in three consecutive runs at 19:30-19:31; the failure moved to root/KQ.

## Fixes in env153/env155/env157

- Retain the accepted Stage 1 graph until TRIM -> seven live graphs (validated by the 19:39 root success).
- Move browser-lock writes out of the KQ/UMA window: group lock at `CHAIN-STOP`, root/group locks only after the root result returns.
- Loader freshness / browser-restart lock: the MERIDIAN start page auto-checks a session marker on load. A new browser session clears stale locks and enables the single button; a reused session stays locked and asks for a full close/reopen. There is no manual clear button. Fully close/reopen the browser between groups.
- Stage 1 parity cap 3; reject odd H0; no odd fallback; dispose rejected stages. Deep parity retries degraded later stages.
- Stage 2/4/5 budgets 5/5/4; Stage 6 fresh triggers 8; Stage 7 triggers 6.
- `cellNeedView=1` and ANY view fallback for the persistent pivot; fresh Stage 6 triggers to avoid a stale pool.

These changes correlate with the 19:39 root success. The evidence does not establish a statistical clean-process success rate; the exploit remains stochastic and requires a fresh WebProcess per group.


## 20:12-20:23: v155 loader regression and v157 fix

- v155 (MERIDIAN live-update loader) was tested for 22 chain runs: only 3 reached CHAIN-DONE; Stage 1 failed 9/22. Three root attempts (mxyypear, mxyyrf65, mxyys5ia) reached `OOB LOAD dry=0` and then produced no root result: App Crash PID=0x45 at 20:13:08, App Crash PID=0x5a at 20:14:40, and a WebProcess restart/console boot around 20:16. No kernel Fatal trap in this window.
- Cause: v155 added loader DOM updates on every chain/env report plus CSS scan/blink animations during the chain and the 0x200/UMA/KQ window. This was removed in v157.
- v157 removes all animations/transitions and freezes the loader from run start until a terminal result (no run-time DOM updates).
- v157 first live run: two Stage 1 stops, then CHAIN-DONE; 20:23:41 `OOB ROOT uid=0 euid=0 pid=66 ... sb585=0`, `ROOT OK`; 7 live graphs at TRIM; no App Crash/panic. This shows the regression is removed in this run; the sample is small.
