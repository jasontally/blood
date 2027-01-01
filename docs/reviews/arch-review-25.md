# Architecture review 25 — Opentitan RV32 machine (ibex PLIC/timer paths)

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `a03128c12`):
- `git show a03128c12` for `std/port.blood`, `compiler/llvm/runtime/riscv32.blood`, `compiler/llvm/runtime/riscv.blood`, `compiler/llvm/riscv32_tests.blood`, `docs/riscv32.md`
- `std/port.blood:239-243` (`port_mmio_write64`) and grep checks for `after_handler`, `virt_entry`

Findings and resolution:
- Low, `compiler/llvm/runtime/riscv32.blood` ISR dispatch: `%isqemu` defined but unused in dispatch (still used by special_read/write). Removed from the dispatch string; compiler tests 6/6 (commit after review).
- Low, `std/port.blood` `port_opentitan_tick_arm`: non-divisor hz rounds down silently. Comment now documents period = 10000/hz, rounding, and None for hz > 10000 (commit after review).
- Note, `docs/riscv32.md` Opentitan paragraph: reset address `0x20000400` and SRAM `0x10000000` rest on author's QEMU run/QEMU source, not checked by the reviewer.

Checked, no defect found: SSA/dominance of ot_entry through otext_complete and otmtdone phi; dispatch routing `%isot` -> ot_entry, `%isq32` (1/3) -> virt_entry, else C6; special read/write include `%isot`; timer ISR writes compare upper before lower, zero handler disarms; PLIC claim 0x48200004 context 0 stride 8, threshold base+0x200000, enable base+0x2000 with stride 32, priority base+source*4; RV32 port block tick slot 5664 and machine word 5752 within 5760; `port_mmio_write64` high-first ordering avoids early compare fire.

Author verification: compiler rebuilt; `blood check` changed files ok; riscv32/riscv64 tests 6/6; QEMU PASS: opentitan 22/22 (`RTOS_RV32_SUMMARY PASS=22 FAIL=0 TICK_HZ=1000`), RV32 virt imafc/imac 22/22, sifive_e 10/10, RV64 virt single 22/22 + SMP 5/5, sifive_u single 22/22 + SMP 5/5, microchip-icicle-kit 22/22, spike 21/21; `blood test rtos` 91/91. No blocker/high/medium findings.
