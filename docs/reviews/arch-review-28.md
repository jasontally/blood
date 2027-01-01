# Architecture review 28 — RiscvServerRef RV64 machine (ACLINT mtimer layout, no PLIC)

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `dc93c5f3b`):
- `git show dc93c5f3b` for `std/port.blood`, `compiler/llvm/runtime/riscv64.blood`, `compiler/llvm/runtime/riscv.blood`, `compiler/llvm/riscv64_tests.blood`, `docs/riscv64.md`

Findings and resolution:
- Low, `docs/riscv64.md` lines 56–58: overlong line broke wrap. Rewrapped (commit after review).
- Note, `compiler/llvm/riscv64_tests.blood`: assertions only checked `mach == 9` and `%isref`, not the mtimer constants. Added assertions for `add i64 33554432, %h8` (0x02000000) and `inttoptr i64 33587192 to ptr` (0x02007FF8) (commit after review); tests 3/3.
- None: `%isref` dominates tick/ext uses; nested select chain keeps non-ref addresses (`clint+0x4000`/`+0xBFF8`); ext branches to after_handler for ref without PLIC read; server-ref addresses match ACLINT layout; `select_machine` fails closed on RV32; `current_machine` maps 9; MSIP path unchanged.

Author verification: compiler rebuilt; `blood check` changed files ok; riscv32/riscv64 tests 6/6; QEMU PASS: riscv-server-ref 21/21 (`RTOS_RV64_SUMMARY PASS=21 FAIL=0 TICK_HZ=1000`, PLIC check skipped), milkv-duo 22/22, k230 22/22, microchip-icicle-kit 22/22, spike 21/21, RV64 virt single 22/22 + SMP 5/5, sifive_u single 22/22 + SMP 5/5, RV32 virt imafc/imac 22/22, sifive_e 10/10, opentitan 22/22; `blood test rtos` 91/91. No blocker/high/medium findings.
