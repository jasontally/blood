# Architecture review 9: RISC-V std.port / std.target runtime helpers

Fresh Haiku 5.5 review (`opencode-go/claude-haiku-5-5#low`):
APPROVE WITH NOTES. No blocker/high/medium findings. Low notes: doc comment
on `emit_target_op` claimed every non-S3 target traps while RISC-V StartCore1
returns 0; supported RISC-V special-register IDs needed documenting. Both fixed
in comments. Reviewer did not run hardware/QEMU; std.port tick/IRQ remains
outside this change.

Changes:
- `compiler/llvm/llvm_rt_glue.blood`: dispatch `Riscv32Imac`/`Riscv32Imafc` to
  `emit_riscv_target_op` for IrqSave/Restore, CoreId, SpecialRead/Write,
  ContextSwitch/Prepare, Halt, FnAddr, PortRootAddr, TaskTrampolineAddr,
  Syscall, StartCore1.
- `compiler/llvm/runtime/riscv32.blood`: emit weak hidden RISC-V helpers
  (mstatus irq save/restore, core id 0, wfi halt, ecall syscall, 64-byte
  cooperative RV32 context frame prepare/switch, 8192-byte port block, task
  trampoline, limited special CSR read/write), attribute #3 naked for switch.

Evidence:
- Installed Blood 0.0.26 built this compiler (`blood build --dev
  blood.drive.main`); sealed new std store (391 files).
- Built a riscv32imac probe calling irq_save/restore, core_id,
  context_prepare and including context_switch: text 66412, bss 304.
- llvm-objdump confirmed context_switch saves frame, stores sp at 0(a0),
  switches to a1, restores ra/s0-s11/a0, adds 64, ret.
