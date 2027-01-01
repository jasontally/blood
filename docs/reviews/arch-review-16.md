# Architecture review 16 — RISC-V 64 targets, ABI, and std.target/std.port widening

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (diff `8f524d72b..977f2d07e`):
- `compiler/codegen/target_profile.blood` — full riscv64 diff
- `compiler/codegen/abi.blood` — riscv64 FP shape classification, lines ~2229–2400
- `compiler/ir/intrinsics.blood` — lines 614–625 (`ROW_TARGET_*` widening)
- `compiler/llvm/llvm_rt_glue.blood` — full riscv64 diff (`emit_riscv_target_op`, `emit_target_op`, `volatile_width_ok`)
- `std/target.blood` — full diff (lines 1–100)
- `std/hw.blood` — full diff
- `std/port.blood` — full diff, `irq_clear_pending` at 478–480
- Caller check: `compiler/llvm/ffi/caggregate.blood` lines 66, 152, 200, 369–370, 434–435, 475

Findings:
- Low, `std/port.blood` `irq_clear_pending`: RV64 QEMU `virt` path was an undocumented no-op. Fixed by documenting the PLIC/CLINT behavior in the `///` comment (commit after review).
- Info, `compiler/ir/intrinsics.blood:617–625`: widening `ROW_TARGET_CONTEXT_*`, `FN_ADDR`, and `TASK_TRAMPOLINE_ADDR` to 64 bits applies to every target; RV32/Xtensa emitters truncate on input and zero-extend output, verified consistent.
- Info, `std/port.blood` wide paths: CLINT (`0x0200_4000` / `0x0200_BFF8`), PLIC (`0x0c00_0000` / `0x0c00_2000`), and 10 MHz timebase match QEMU `virt`.

Verification (author): `blood check` on compiler/llvm, compiler/codegen, compiler/drive_core, compiler/emit, compiler/ir, std/port.blood, std/target.blood, std/hw.blood = ok; 165 targeted tests passed; QEMU rv64 probe PASS 21/21 on riscv64imafdc and riscv64imafdcv. Reviewer did not rerun commands; reviewed diffs only.
