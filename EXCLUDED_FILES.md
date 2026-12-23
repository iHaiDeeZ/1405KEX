# Excluded material

This package is a focused root-only disclosure bundle. The following material is intentionally **not** included; originals remain in the private research workspace.

| Excluded material | Reason |
|---|---|
| Raw runtime logs (`access.log`, `results.log`, active serial/UART captures, crash dumps) | Contain full session/network data and unrelated runs; only selected, sanitized excerpts are included. |
| Firmware/kernel images (`*k.elf`, `*libkernel*.elf`, `kernel.elf`, PUP/PKG files) | Binary firmware/analysis artifacts; not redistributed. |
| HEN ring-0 shellcode blob (`fuzz/hen1405_sc.js` original), HEN patch table (`fw14_patch_kexec_1405.js`), HEN loader (`fuzz/hen_1405_def.js`), HEN payloads (`patches/hen_*_v2.bin`) | HEN/GoldHEN loading was deferred and is out of scope. The package substitutes an inert, empty `poc/fuzz/hen1405_sc.js` stub so the root-only PoC loads; never enable `hen=1`. |
| GoldHEN assets (`archive/goldhen/*`) | Out of scope (removed from the root flow). |
| Legacy pre-MERIDIAN runtime tree | Superseded by `poc/meridian/`. |
| Existing 14.04 disclosure packages/zips and old submission drafts | Separate prior work; not part of this 14.05 root report. |
| Full internal research notes (HEN run logs, prior 14.04 campaign notes, capability hunts) | Internal working documents; this package contains the focused report and selected evidence. |
| Real LAN/console network addresses and local workstation paths | Replaced by TEST-NET-1 placeholders (`192.0.2.x`) or removed. |
| Other runtime harnesses/fuzzers/route experiments not required for the root PoC | Not needed to review or reproduce the reported root chain. |

## HEN note

The root PoC source still contains dormant HEN hooks (and strings referencing HEN loader files) inherited from the tested build. Root mode (`root=1`) sets `henRequested=false`, never fetches the HEN loader/table, never arms the HEN gate, and never runs the HEN shellcode path. The real HEN shellcode is not present in this package.

## Exact copies

`poc/meridian/meridian1405.js` and `poc/index.html` are sanitized copies of the tested root source (see `SANITIZATION.md` for the specific transformations and hashes). `poc/fuzz/routeoob1405.js` is copied unchanged. `poc/meridian/fonts/test.ttf` is the test font copied as-is.
