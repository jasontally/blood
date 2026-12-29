# Architecture review 10: direct RISC-V context switch in std.port

Fresh Haiku 5.5 review (`opencode-go/claude-haiku-5-5#low`):
APPROVE WITH NOTES. No blocker/high/medium findings. Low note: std/target.blood
module doc still said target primitives lower only on ESP32-S3 (fixed to
include bare-metal RISC-V). Reviewer noted out-of-scope assumptions
(port_ctx_slot valid for bootstrap ids, target_context_switch writes outgoing
SP) are confirmed by the hardware PASS log and reviewed runtime helpers.

Changes:
- `std/target.blood`: added `SpecialReg.PortMode` (0 = Xtensa syscall switch,
  1 = direct cooperative RISC-V switch), updated module doc.
- `std/port.blood`: direct context_switch path for RISC-V (store current core
  slot, load target SP, call target_context_switch, restore interrupts);
  S3 syscall path unchanged; added `bootstrap_context(core)`.
- `compiler/llvm/runtime/xtensa.blood`: special_read code 10 returns 0.
- `compiler/llvm/runtime/riscv32.blood`: special_read code 10 returns 1.

Evidence:
- Rebuilt compiler (`blood build --dev blood.drive.main`) and sealed
  `stdstore-new` (391 source files).
- Built C6 hardware probe with stdstore-new; flashed at 0x100000; serial
  output repeatedly `context switch C6 PASS` (667 bytes / 8 s), exercising
  context_create -> direct switch -> worker marker write -> switch to
  bootstrap -> marker verify -> context_destroy.
- Known gaps remain: std.port tick/IRQ still S3-specific; no port/esp32c6;
  no spawn/yield/delay RTOS probe yet.
