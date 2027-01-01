# Architecture review 27 — MilkvDuo RV64 machine (C906 ACLINT/PLIC bases)

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `f447df90b`):
- `git show f447df90b` for `std/port.blood`, `compiler/llvm/runtime/riscv64.blood`, `compiler/llvm/runtime/riscv.blood`, `compiler/llvm/riscv64_tests.blood`, `docs/riscv64.md`

Findings and resolution:
- Low, `compiler/llvm/riscv64_tests.blood:166-167`: new assertions are IR-string checks only; no unit test that `.MilkvDuo` fails closed on RV32 or `current_machine()` maps 8. Accepted limit: the QEMU milkv-duo probe exercises `current_machine()` mapping 8 end-to-end (UART/PLIC/ACLINT addresses), and the RV32 guard is identical to the reviewed SifiveU/MicrochipIcicle/Spike/K230 guards.
- Low, `std/port.blood` `port_clint_base`: MilkvDuo relies on the 10 MHz default timebase. QEMU probe passes with exact tick/smoke counts at `TICK_HZ=1000` (period 10,000 ticks), confirming 10 MHz; docs state 10 MHz.
- Info, `docs/riscv64.md`: long paragraph line rewrapped (commit after review).

Checked, no issue: MilkvDuo bases (ACLINT `0x74000000` +0x4000/+0xBFF8/+0, PLIC `0x70000000` claim `0x70200004 + hart<<13`) do not overlap other machines; nested selects preserve the default path for virt/sifive_u/microchip/spike/k230; IR types (`%ismilkv` i1, selects i64/ptr) valid; machine word 8 at offset 16380; RV32 fail-closed list matches code.

Author verification: compiler rebuilt; `blood check` changed files ok; riscv32/riscv64 tests 6/6; QEMU PASS: milkv-duo 22/22 (`RTOS_RV64_SUMMARY PASS=22 FAIL=0 TICK_HZ=1000`), k230 22/22, microchip-icicle-kit 22/22, spike 21/21, RV64 virt single 22/22 + SMP 5/5, sifive_u single 22/22 + SMP 5/5, RV32 virt imafc/imac 22/22, sifive_e 10/10, opentitan 22/22; `blood test rtos` 91/91. No blocker/high/medium findings.
