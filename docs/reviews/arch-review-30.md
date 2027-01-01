# Architecture review 30 — QEMU machine timer helpers

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Initial verdict on
commit `a462ecfef`: **APPROVE WITH NOTES**. Re-review of fix commit
`724029a49`: **APPROVE** (no findings).

Files/ranges read:
- `git show a462ecfef` for `std/port.blood`, `docs/riscv32.md`, `docs/riscv64.md`
- `std/port.blood` lines 86–150, 225–260, 286–300, 320–345 against
  `port_mtime_addr` and `port_virt_tick_arm`
- Re-review: `git show 724029a49` and `std/port.blood` lines 235–350 plus
  dispatch call sites at 254, 264, 278, 795–815, 922

Findings and resolution:
- Low, `std/port.blood`: timebase table was duplicated between
  `port_virt_tick_arm` and `qemu_time_hz`. Extracted canonical
  `port_timebase_hz()` and used it in both places.
- Low, `std/port.blood`: `qemu_time_hz()`/`qemu_time_now()` did not fail closed
  on `Machine.Esp32C6`. Added `assert false` guards on ESP32-C6 (ESP32-C6 uses
  its own SYSTIMER layer).
- None: existing QEMU tick behavior and timebase values unchanged; OpenTitan
  timer offset/rate matches existing code; RV32/RV64 compile.

Author verification after fixes: compiler rebuilt and sealed store rebuilt;
`blood check std/port.blood` ok; compiler riscv32/riscv64 tests 5 executed/6
passed/cached 1 failed 0; all 11 QEMU probes re-run and pass; QEMU virt RV64/RV32
and sifive_u DeviceVerify/Demo pass. No blocker/high/medium findings.
