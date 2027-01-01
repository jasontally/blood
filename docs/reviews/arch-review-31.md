# Architecture review 31 — QEMU ShaktiC RV64 machine

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict on commit
`34821a66f`: **APPROVE WITH NOTES**. Follow-up on cosmetic fixes: **APPROVE
WITH NOTES** (only pre-existing long lines outside the changed paragraph
remained).

Files/ranges read:
- `git show 34821a66f` for `std/port.blood`, `compiler/llvm/runtime/riscv64.blood`,
  `docs/riscv32.md`, `docs/riscv64.md`
- `compiler/llvm/runtime/riscv.blood:8-13`; `riscv64.blood:241, 351-378`
- `shakti_c.c:21-150` (ACLINT/PLIC/UART/RAM base; RAM size is machine `ram_size`,
  verified 128 MiB by QEMU `info mtree`: `0x80000000-0x87ffffff`)

Checks/findings:
- None: machine code 12 appended after 0-11 so existing discriminants unchanged;
  RV32 fail-closed list and `current_machine` mapping match docs.
- None: no runtime code change needed. Default paths match shakti_c: MSIP
  `0x02000000` = ACLINT swi, mtimecmp `0x02004000` / mtime `0x0200BFF8` at
  10 MHz, PLIC claim `0x0c200004` (context 0); machine 12 takes the default
  tick/soft/ext branches.
- Low: docs/riscv64 long line and runtime comment wrap — rewrapped. ShaktiC
  paragraph now within the doc's existing wrapping; remaining >100-column lines
  are pre-existing.
- Low: 128 MiB claim confirmed from QEMU qtree output (source uses machine
  `ram_size`).

Author verification: compiler and std-store rebuilt; `blood check` ok; compiler
riscv32/riscv64 tests 6/6; QEMU shakti_c probe 21/21 (`RTOS_RV64_SUMMARY PASS=21
FAIL=0 TICK_HZ=1000`, PLIC check skipped: no wired source); shakti_c UART
DeviceVerify and Demo pass; all 16 QEMU probe runs across 12 machines pass.
No blocker/high/medium findings open.
