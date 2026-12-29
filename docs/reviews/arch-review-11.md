# Architecture review 11: C6 Ccount counter CSR

Fresh Haiku 5.5 review of C6 cooperative tick and compiler Ccount change
(`opencode-go/claude-haiku-5-5#low`): APPROVE WITH NOTES. Low note: header
comment still said read 2 = cycle; updated to document C6 machine performance
counter CSR 0x7e2 and why `rdcycle` traps illegal on C6.

Change:
- `compiler/llvm/runtime/riscv32.blood`: special_read code 2 (Ccount used by
  std.port.cycle_count) reads `csrr $0, 0x7e2` instead of `rdcycle`.
  `rdcycle` raised Illegal instruction on ESP32-C6 (MCAUSE=2, MTVAL=0xc0002573).

Evidence:
- Rebuilt compiler and re-sealed stdstore-new (391 files).
- C6 RTOS probe start/spawn/yield/delay ran without panic through
  SYSTIMER cooperative ticks; full probe evidence is recorded in
  PureBloodedRTOS docs/reviews/arch-review-11.md.
