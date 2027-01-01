# Architecture review 19 — RV32 QEMU virt machine, CLINT/PLIC dispatch, and FPU frame init

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `da4f84deb` on top of `2828b805a`):
- `compiler/llvm/runtime/riscv32.blood`: `special_read`/`special_write` (~l.84–99), `context_prepare` mstatus (~l.100–106), ISR dispatch (~l.285–312)
- `compiler/llvm/riscv32_tests.blood`: added assertions (~l.211–217)
- `std/port.blood`: `port_mmio_write64` (read for ordering), `select_machine`/`Machine` (~l.67–88), `context_create` (~l.269–273), `context_switch` (~l.337–341), `irq_register`/`enable`/`disable`/`clear_pending` (~l.473–552), `tick_timer_start`/`stop` virt branches (~l.577–693)
- `docs/riscv32.md` new QEMU virt RTOS section

Findings and resolution:
- Low, `riscv32.blood` `vtick_rearm`: mtime read lo then hi without a consistency check. Fixed to read hi, lo, hi and retry while the high word changes (commit after review).
- Low, `std/port.blood`: awkward `irq_clear_pending` doc wrap and long `context_switch` comment line. Fixed (commit after review).
- Note: unit tests assert IR substrings for the virt path; runtime behaviour is covered by the QEMU RV32 probe.
- Checked no issue: SSA dominance and unique labels in the new dispatcher; carry computation; mtimecmp high=-1/low/high write order; CLINT/PLIC constants; ESP32-C6 default path unchanged (machine word 0, PortMode 1); PortMode 3 in `context_create`/`context_switch`.

Author verification: compiler rebuilt; `blood check` on riscv32.blood and std/port.blood ok; `blood test compiler/llvm/riscv32_tests.blood compiler/llvm/riscv64_tests.blood` 6/6; QEMU riscv32 virt probe PASS 22/22 on `riscv32imafc` and `riscv32imac`; RV64 single-hart PASS 22/22 and 2-hart SMP PASS 5/5 re-run unchanged. No blocker or high findings.
