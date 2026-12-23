# syscall 585 = is_in_sandbox (handler and live results)

## Result

- **sys585 returns `fd_rdir != rootvnode`:** `1` = sandboxed, `0` = not sandboxed.
- The jailbreak patches `fd_rdir` and `fd_jdir` to `prison0->pr_root` (the root vnode) and verifies the readback inside the KQ stage.
- **Live result is confirmed 0:**
  - 2026-12-22 19:47:49, run `mxyxsxd1` (env154): `OOB SYS585 sandboxed=0 raw=0 sys253=0 ...`; `ROOT OK ... sandbox585=0 ... (NOT sandboxed at sys585)`.
  - 2026-12-22 20:23:41, run `mxyz315m` (MERIDIAN v157): `OOB SYS585 sandboxed=0 raw=0 sys253=0 (585 = fd_rdir != rootvnode)`; `OOB ROOT uid=0 euid=0 pid=66 sb585=0 sb253=0 jail=1 kqClosed=1 ok=1`; `ROOT OK ... sandbox585=0 ... (NOT sandboxed at sys585)`.

## 14.04 handler (sys585, static address 0xffffffff8254a120)

```asm
mov     rax, qword ptr [rdi + 8]        ; td->td_proc
mov     rbx, qword ptr [rax + 0x48]     ; proc->p_fd
lea     r14, [rbx + 0x48]
; lock filedesc
lea     rcx, [rip + 0x1decd36]          ; rootvnode
mov     rax, qword ptr [rbx + 0x18]     ; fdp->fd_rdir
xor     edx, edx
cmp     rax, qword ptr [rcx]
setne   dl                              ; 1 if different
mov     qword ptr [r12 + 0x398], rdx    ; td_retval[0]
; unlock, xor eax,eax; ret
```

## 14.05 equivalent (KQ-relative RVA 0xb4abc0)

The 14.05 kernel contains the same instruction sequence:

```asm
mov     rax, qword ptr [rdi + 8]
mov     rbx, qword ptr [rax + 0x48]
mov     rax, qword ptr [rbx + 0x18]
cmp     rax, qword ptr [rip + 0x1dec296]   ; rootvnode
setne   dl
mov     qword ptr [r12 + 0x398], rdx        ; td_retval[0]
xor     eax, eax
ret
```

## Name-table conflict

| Syscall | libkernel_web stub | libkernel name-table label | Kernel handler behavior |
|---|---|---|---|
| 585 | `0x2bc50` (stub encodes `mov rax, 585`) | `ipmimgr_call` | compares `fd_rdir` with `rootvnode`, returns 0/1 |
| 253 | `0x2d350` (stub encodes `mov rax, 253`) | `is_in_sandbox` | extracts a bit from `proc + 0xa8` (`bextr`) |
| 622 | separate | `ioctl` | actual `ipmimgr_call` per kernel research |

The libkernel names and syscall numbers are inconsistent in this region. The kernel handler and syscall-name table show **585 = is_in_sandbox**; sys253 is not the sandbox test.

## Probe in package source

- Stubs: `585: 0x2bc50`, `253: 0x2d350`.
- After KQ close/restore, `routeoob1405.js` calls `sc(585, [])` and `sc(253, [])` and logs `OOB SYS585 sandboxed=<0/1> raw=<r> sys253=<r>`.
- `uref1405_env.js` logs `ROOT OK ... sandbox585=<r> sandbox253=<r> ...`; nonzero 585 emits `ROOT SYS585 WARNING` and changes the title.
- Live results confirm the expected 0. sys253 also returned 0 in both live runs; it is a capability-bit diagnostic, not a sandbox result.

## Scope note

sys585 tests only `fd_rdir` vs `rootvnode`. Other Sony policy mechanisms (DevFS hiding, capability/authid gates, per-syscall checks) are separate and are not implied to be removed by sys585=0.
