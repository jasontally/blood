# Architecture review 23 — MicrochipIcicle RV64 machine and 192-source RV64 IRQ table

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `298b98505`):
- `git show 298b98505` for `std/port.blood`, `compiler/llvm/runtime/riscv64.blood`, `compiler/llvm/riscv64_tests.blood`, `docs/riscv64.md`
- `std/port.blood` lines 126–152 (PLIC priority/threshold/enable)
- `compiler/llvm/runtime/riscv64.blood` lines 342–363 (ISR dispatch ext path)

Findings and resolution:
- Low, `compiler/llvm/riscv64_tests.blood:159-160`: new assertions are substring checks; no unit test for `select_machine` fail-closed or source-90 word math. Runtime coverage is via the QEMU microchip probe (PLIC source 90 IRQ test PASS 22/22); noted as accepted limit.
- Low, `std/port.blood` `select_machine` comment: "the RV64 runtime is QEMU-only" was incomplete for `MicrochipIcicle`. Comment updated to list the QEMU CLINT/PLIC RV64 machines (virt, sifive_u, microchip-icicle-kit) (commit after review).
- Note: docs say microchip-icicle-kit starts all harts at kernel entry; this rests on the author's QEMU probe (both harts observed running; RV64 `_start` parks hart 1) rather than a test in this repo.

Checked: IRQ table 2 harts end at 8544 + 2*3072 = 14688 before machine word at 16380; source 90 maps to enable word index 2/bit 26; runtime claim >=192 or hart >=2 skips and completes; `port_irq_source_limit()` used by all IRQ APIs; RV32/Xtensa keep 32; machine enum/fail-closed/current_machine/timebase match.

Author verification: compiler rebuilt; `blood check` changed files ok; riscv32/riscv64 compiler tests 6/6; QEMU PASS: microchip-icicle-kit 22/22, RV64 virt single 22/22, RV64 virt SMP 5/5, sifive_u single 22/22 and SMP 5/5, sifive_e 10/10, RV32 virt imafc/imac 22/22; `blood test rtos` 91/91. No blocker/high/medium findings.
