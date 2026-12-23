# Chain stage summary (root build)

## Userland chain (index.html)

- **Stage 1 — H0 leak:** zeroed ArrayBuffer reclaims the freed FontCascadeFonts; engine grows the fallback vector and writes a 0x80 H0 allocation pointer. `S1-UREF-HIT` identifies the reclaim. Up to 3 attempts; only even low bits are accepted; rejected attempts are disposed.
- **Stage 2 — H0 free:** fresh trigger with fake FCF vector `m_buffer=H0, cap=1, size=1`; vector growth allocates H1, copies H0[0], frees H0, stores new range at H1[1].
- **Stage 3 — string reclaim:** 108-character 8-bit inline strings (0x80 allocation) reclaim H0; a marker append identifies the JS string occupying H0. Post-measure spray adds the second string batch.
- **Stage 4/5 — StringImpl header writes:** fake FCF vectors write FontRanges pointers into H0+4 (string length) and H0+8 (`m_data`), yielding a huge-length/out-of-bounds read.
- **Stage 6 — fresh trigger/huge read:** fresh trigger creates/measures a target FCF, restores `m_data`, and performs the huge read; fresh candidate creation avoids the old pre-created pool ceiling.
- **Stage 7 — addrof/pivot:** cellscan/view candidates and a target fake FCF write; `S7-PIVOT`/`S7-PIVOT-API` build native read/write/call helpers used by the persistent env.

## Kernel chain (fuzz/routeoob1405.js)

- Exact `0x200`-byte RTM_GET route request; the kernel consumes `0x238`, exposing a `0x38` OOB read from user offsets `0x188..0x1bf`.
- OOB payload redirects `fd_ofiles` to a user fake fd array and installs fd19 as a fake file/kqueue object.
- UMA calibration places a predictable 0x200 bucket; pre-filled pipe and kqueue provide the consumer.
- Shortened `sigsetjmp`/`siglongjmp` frames drive ROP chains: leak kbase, read `p_fd`/`fd_ofiles`, install fake fd, kernel read/write, repair.
- Jailbreak: current credentials -> uid/euid 0, root auth/caps, prison0, `fd_rdir`/`fd_jdir` = rootvnode.
- KQ close/restore; real `getuid`/`geteuid`/`getpid`; sys585 probe live-confirmed 0; `ROOT OK`.

## Reliability features in this build

- Browser-restart lock at chain-group stop/root result; three-trial groups; fresh browser process between groups.
- Stage 1 graph retained for 7-graph KQ heap state; no lock writes inside KQ/UMA window.
- Fresh Stage 6 triggers, `cellNeedView=1`, ANY view fallback, reduced attempt budgets.

The complete chain source is in `poc/`; selected root-run lines are in `root-success-mxyz315m.txt` (v157) and `root-success-mxyxhlz3.txt` (env153).
