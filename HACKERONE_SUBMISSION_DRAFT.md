# HackerOne submission draft

> Prepared for private submission. Adjust program-specific fields before sending. This is a draft, not a submitted report.

## Report title

PS4 14.05: WebKit FontCascadeFonts UAF chain to kernel read/write and uid=0 root

## Weakness

Primary: Use After Free (CWE-416) in WebKit `FontCascadeFonts` fallback realization.
Secondary: Out-of-bounds Read (CWE-125) in the kernel route-socket `RTM_GET` consumer; Improper Privilege Management (CWE-269) in the kernel credential/root-directory stage.

The chain combines two defects: the WebKit UAF supplies the browser-reachable memory-corruption primitive, and the route OOB read supplies the kernel kqueue/fake-fd consumer used for kernel read/write and root. If the program requires one defect per report, split the WebKit UAF (primary) from the kernel route OOB consumer; this draft presents them together because the demonstrated impact is a full browser-to-root chain.

## Severity (suggested; program to confirm)

Suggested: **Critical**.

Provisional CVSS 4.0 vector:

```text
CVSS:4.0/AV:N/AC:H/AT:P/PR:N/UI:A/VC:H/VI:H/VA:H/SC:H/SI:H/SA:H
```

This is not a vendor-assigned score. `AC:H` reflects allocator/timing stochasticity; the impact is full console compromise from browser content.

## Affected asset

Sony PlayStation 4, system software **14.05**, stock browser/WebKit. Tested on one retail console. HEN/GoldHEN were not installed or used.

## Summary

A crafted web page in the PS4 14.05 browser triggers a use-after-free of `FontCascadeFonts` while `FontCascade::width()`/`realizeFallbackRangesAt()` are using it. A `FontFace` loaded-promise getter changes the canvas font and crosses the `FontCascadeCache` prune while the old `FontCascadeFonts` is still in use. The freed object/vector is reclaimed with ArrayBuffers and inline strings, producing controlled writes and a huge-length string read. The chain builds address-of and native read/write/call helpers.

The chain then uses a kernel route-socket `RTM_GET` out-of-bounds read (a `0x200`-byte request consumed as `0x238` bytes; `0x38` OOB bytes) to install a fake descriptor/kqueue consumer, obtains kernel read/write via shortened `sigsetjmp`/`siglongjmp` chains, repairs the descriptor table, and patches the current process credentials and root directories. Root was verified with real `getuid`/`geteuid`/`getpid` syscalls.

## Steps to reproduce

1. Serve the attached root-only PoC on a private LAN host (port 8080).
2. Fully close and reopen the browser on a freshly booted 14.05 console.
3. Open `http://<host>:8080/index.html`.
4. The page checks freshness automatically. It should show `READY` / `Fresh session.` and an enabled button; if it shows `LOCKED`, fully close/reopen the browser first. There is no clear button.
5. Press `ROOT (uid=0) // LOAD` — the only button. One click runs up to three trials.
6. Observe the host `results.log` for `OOB ROOT uid=0 ...`, `OOB ROOT SUMMARY ... GETUID0=1`, and `ROOT OK ...`.
7. After a root result or stopped group, fully close/reopen the browser before any further attempt; a new session auto-clears stale locks.

Use the root-only path only. Do not pass `hen=1`; HEN assets are not included.

## Expected vs actual

- Expected/unmodified: the WebContent process remains sandboxed and cannot obtain kernel memory access or `uid=0`.
- Actual: the chain reaches `OOB ROOT uid=0 euid=0 pid=<pid> ... jail=1 kqClosed=1 ok=1` and `ROOT OK`; the v157 loader run at 20:23 reached `uid=0 euid=0 pid=66`, `sb585=0`. Root identity was verified with real syscalls. The kernel stage also verified `fd_rdir == fd_jdir == rootvnode`, `prison == prison0`, and root/all-ones credential fields.

## Evidence

- `evidence/root-success-mxyz315m.txt` — selected log lines from the 20:23 MERIDIAN v157 root run.
- `evidence/root-success-mxyxhlz3.txt` — selected log lines from the 19:39 env153 root run.
- `evidence/trial-audit-v155-v157.md` — trial audit of loader stability.
- `evidence/sys585-is_in_sandbox.md` — kernel handler/stub analysis and live sys585 results.
- `evidence/root-kq-reliability.md` — KQ allocator-state and process-reuse findings.
- `poc/` — root-only PoC source and reproduction instructions.
- The full report is in `REPORT.md`.

## Impact

Browser content on a retail PS4 14.05 can escalate to kernel memory read/write and a root (`uid=0`) process. This bypasses the browser sandbox and gives full control of the console, without a devkit or prior HEN installation.

## Remediation

- Backport/audit the WebKit `FontCascadeFonts`/`FontCascade::width` lifetime fix (strong reference across reentrant getters and cache pruning); add a regression test for the loaded-promise getter/prune sequence.
- Fix the kernel route `RTM_GET` length validation (`0x200` request vs `0x238` read); reject over-length parses.
- Harden `fd_ofiles`/`fd_ofileflags` and kqueue paths against fake-file installation from OOB-consumed fields.
- Do not treat sys585 alone as the security boundary; protect credentials, root directories, and capabilities independently.

## Notes and handling

- Internal chain identifier `UREF2` (the `CVE-UREF2` log prefix is not an assigned CVE).
- sys585 is the `is_in_sandbox` fd_rdir/rootvnode check; sys253 in the libkernel name table is mislabeled and is not the sandbox test. **sys585 returned 0 live** in the 19:47 env154 run and the 20:23 v157 run (`OOB SYS585 sandboxed=0`).
- HEN/GoldHEN are deferred and excluded from this report.
- The exploit is stochastic and requires a fresh browser process per group; a larger reliability study is pending. The MERIDIAN v157 single-button static loader and automatic freshness check were live-tested in the 20:23 root run. An earlier live-update v155 loader was removed after it correlated with chain/root regressions (3/22 chain-done, 0/3 root, two WebProcess crashes).
