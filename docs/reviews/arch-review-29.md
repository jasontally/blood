# Architecture review 29 — TtAtlantis and XiangshanKunminghu RV64 machines

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `5a87a10f3`):
- `git show 5a87a10f3` for `std/port.blood`, `compiler/llvm/runtime/riscv64.blood`, `compiler/llvm/runtime/riscv.blood`, `compiler/llvm/riscv64_tests.blood`, `docs/riscv64.md`
- `std/port.blood` lines 206–233 and 925–940 for context

Findings and resolution:
- Medium, `std/port.blood` `send_crosscore_yield`: fallback `port_clint_base()` wrote MSIP at 0x02000000 on `TtAtlantis`, which has no MSIP/swi device. Fixed to fail closed (return false) for `TtAtlantis` and `RiscvServerRef` before any MMIO write (commit after review). Single-core probes unaffected; rebuilt and re-ran tt/xiangshan 21/21.
- Low, `docs/riscv64.md`: malformed wrap around `.XiangshanKunminghu`/microchip text and stray line break in tick timebase doc. Rewrapped and reformatted (commit after review).
- None: machine codes 10/11, RV32 fail-closed, runtime `%istt`/`%isxs` nested selects (TT mtimecmp 0xA2188000/mtime 0xA2180000 at 1 GHz; XS mtimecmp 0x38004000/mtime 0x3800BFF8/MSIP 0x38000000 at 1 MHz), `%noplic` skip for ref/tt/xs, port-block bounds, non-new machines unchanged.

Author verification after fixes: compiler rebuilt; std store rebuilt; `blood check std/port.blood` ok; riscv32/riscv64 tests 6/6; QEMU PASS: tt-atlantis 21/21 (`-smp 1 -bios`, `RTOS_RV64_SUMMARY PASS=21 FAIL=0 TICK_HZ=1000`), xiangshan-kunminghu 21/21 (`-bios`), riscv-server-ref 21/21, milkv-duo 22/22, k230 22/22, microchip-icicle-kit 22/22, spike 21/21, RV64 virt single 22/22 + SMP 5/5, sifive_u single 22/22 + SMP 5/5, RV32 virt imafc/imac 22/22, sifive_e 10/10, opentitan 22/22; `blood test rtos` 91/91. No blocker/high findings.
