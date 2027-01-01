# Architecture review 22 — SifiveE RV32 machine and RV32 port block trim

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `8b87ddf4b`):
- `std/port.blood` (diff; port constants lines 27–45, `Machine`/`select_machine`/`current_machine`, `port_virt_tick_arm` ~146–147)
- `compiler/llvm/runtime/riscv32.blood` (diff; machine word at 5752, special read/write and ISR dispatch `%isqemu`, offsets 1088, 4640, 5664, 5728, 5736, 5744, 5752)
- `compiler/llvm/riscv32_tests.blood` (diff: machine code 3, `%isqemu`, `[5760 x i8]`)
- `docs/riscv32.md` (diff)

Findings and resolution:
- Low, `std/port.blood:149` (`port_virt_tick_arm` doc): said 1000 Hz rounds down to 33 ticks; 32768/1000 = 32 ticks (~1024 Hz). Comment corrected (commit after review). `docs/riscv32.md` did not repeat the 33-tick claim.
- Checked: machine word at 5752..5755 fits the 5760-byte block; roots 0..1023, contexts 1088..4639, IRQ 4640..5663, tick 5664..5695, current/deferred/ISR 5728..5751 all fit; Xtensa and RV64 port block sizes unchanged; `.SifiveE` fails closed on RV64 and `.SifiveU` on RV32; RV32 runtime treats machine 1 (virt) and 3 (sifive_e) as the CLINT/PLIC QEMU path.

Author verification: compiler rebuilt; `blood check std/port.blood` ok; `blood test compiler/llvm/riscv32_tests.blood compiler/llvm/riscv64_tests.blood` 6/6; QEMU PASS: RV64 virt single 22/22 (vlen=256), RV64 virt SMP 5/5, RV32 virt imafc/imac 22/22, sifive_u single 22/22 and SMP 5/5, sifive_e 10/10 (`RTOS_SIFIVE_E_SUMMARY PASS=10 FAIL=0 TICK_HZ=1024`). No blocker/high/medium findings.
