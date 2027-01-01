# Architecture review 26 — K230 RV64 machine (ACLINT/PLIC base selection)

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `06dcdc77b`):
- `git show 06dcdc77b` for `std/port.blood`, `compiler/llvm/runtime/riscv64.blood`, `compiler/llvm/runtime/riscv.blood`, `compiler/llvm/riscv64_tests.blood`, `docs/riscv64.md`

Findings and resolution:
- Low (note): `docs/riscv64.md` cites `PureBloodedRTOS/apps/QemuK230Probe/k230.ld`; reviewer did not open it. Author verified: linker script origin is `0x08000000`, probe ran from reset target and passed 22/22; no change needed.
- None: K230 tick compare `0xF04004000 + 8*hart`, mtime `0xF0400BFF8`, MSIP `0xF04000000 + 4*hart`, PLIC claim `0xF00200004 + (hart<<13)`; `port_clint_base()` returns `0x02000000` and runtime selects existing constants when not K230; machine word at 16380 does not overlap IRQ table (ends 14688); `%isk230` dominates tick/soft/ext uses; IR types valid; `.K230` rejected on RV32; `current_machine` maps 7.

Author verification: compiler rebuilt; `blood check` changed files ok; riscv32/riscv64 tests 6/6; QEMU PASS: k230 22/22 (`RTOS_RV64_SUMMARY PASS=22 FAIL=0 TICK_HZ=1000`), RV64 virt single 22/22 + SMP 5/5, sifive_u single 22/22 + SMP 5/5, microchip-icicle-kit 22/22, spike 21/21, RV32 virt imafc/imac 22/22, sifive_e 10/10, opentitan 22/22; `blood test rtos` 91/91. No blocker/high/medium findings.
