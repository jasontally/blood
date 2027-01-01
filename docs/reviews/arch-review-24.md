# Architecture review 24 — Spike RV64 machine and HTIF tohost/fromhost symbols

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `69b1f36cb`):
- `git show 69b1f36cb` for `std/port.blood`, `compiler/llvm/runtime/riscv64.blood` (~227–233, ~385–388), `compiler/llvm/riscv64_tests.blood` (~161–163), `docs/riscv64.md` (~50–64)
- Searched repo excluding `docs/` for `MicrochipIcicle`; only `std/port.blood` has exhaustive Machine matches.

Findings and resolution:
- Low, `compiler/llvm/runtime/riscv64.blood:230-233`: weak `tohost`/`fromhost` emitted for all RV64 links, not only Spike; default linker placement unverified. Verified: with the default script lld placed `.tohost` at `.bss_end` and `__blood_heap_start` overlapped it. Fixed in `compiler/drive_core/toolchain/riscv_ld.blood` by placing `.tohost` before heap start; retested RV64 virt (heap starts at `.tohost` end + 16) and added linker-script assertions in `riscv_ld_tests.blood` (commit after review).
- Low, same lines: strong user definitions override weak symbols (intended); no duplicate-symbol error. No action.
- None: `Spike` enum, RV32 fail-closed guard, `current_machine` mapping 5, 10 MHz default timebase, RV32/Xtensa unchanged, `@llvm.used` count 10 matches entries, `docs/riscv64.md` matches code. Reviewer did not read `spike.ld`; author verified `.tohost` at 0x80080000 in the RTOS probe.

Author verification: compiler rebuilt; `blood check` changed files ok; linker + riscv32/riscv64 compiler tests 9/9; QEMU PASS: spike 21/21 (`RTOS_RV64_SUMMARY PASS=21 FAIL=0 TICK_HZ=1000`, exit 0, PLIC IRQ check skipped since spike has no PLIC), RV64 virt single 22/22, RV64 virt SMP 5/5, sifive_u single 22/22 and SMP 5/5, microchip-icicle-kit 22/22, sifive_e 10/10, RV32 virt imafc/imac 22/22; `blood test rtos` 91/91. No blocker/high/medium findings.
