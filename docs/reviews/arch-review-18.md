# Architecture review 18 — 32-bit MMIO halves for RV64 CLINT

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read:
- `std/port.blood` lines 66-83, 537-540, 612-615 (commit `75dabd93c` diff).

Findings:
- Info, `std/port.blood:66-83`: hi/lo/hi2 read sequence is the standard tear-safe 64-bit counter read; if high changes, low is re-read after the new high.
- Info, `std/port.blood:79-82`: high-then-low write is safe for both call sites (`tick_timer_start` intermediate is at/above old compare and current time; `tick_timer_stop` writes all-ones high first). No spurious-interrupt risk.
- Low, `std/port.blood:66-83`: doc comments should explain the write-order spurious-interrupt reasoning. Left as a follow-up documentation note; no code change.
- Low, `std/port.blood:82`: comment should say "accesses" not "access". Left as a follow-up documentation note; no code change.
- Info, portability: removes 64-bit volatile access from shared code; C6 riscv32imac build passes; QEMU RV64 probe passes 21/21.

Verification: host check ok, lint 0 findings, test 471/471; C6 DeviceVerify Entry 0x42020020 `.flash.text` 0x42020020; QEMU riscv64imafdc probe `RTOS_RV64_SUMMARY PASS=21 FAIL=0 TICK_HZ=1000`.
