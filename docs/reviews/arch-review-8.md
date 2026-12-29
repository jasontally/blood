# Architecture review 8: bare-metal RV32 compiler port (v0.0.26 base + Xtensa)

Scope: port Matt Silverlock's bare-metal `riscv32imac`/`riscv32imafc` target
support onto Blood v0.0.26's `TargetSpec` model while keeping the existing
Xtensa ESP32-S3 target intact. Reviewed in fresh Haiku 5.5 sessions over the
`git diff HEAD` chunks below.

## Chunks and verdicts

| Chunk | Files | Verdict |
| --- | --- | --- |
| 1 | `compiler/codegen/target_profile.blood`, `abi.blood`, `c_ffi.blood`, `simd_target.blood`, `def.blood` | APPROVE WITH NOTES |
| 2 | `compiler/emit/cc/flags.blood`, `cc/stage.blood`, `cc/probe.blood`, `libllvm.blood`, `libllvm/load.blood`, `direct/bucket.blood` | CHANGES REQUESTED -> fixed |
| 3 | `compiler/llvm/ir.blood`, `llvm_unit_entry.blood`, `llvm_body.blood`, `runtime/freestanding.blood`, `runtime/sigs.blood`, `runtime/export_frame.blood`, `runtime/wasm_math.blood` | APPROVE WITH NOTES |
| 4a | `compiler/llvm/ffi/caggregate.blood`, `trampoline_emit.blood` | APPROVE WITH NOTES |
| 4b | `compiler/llvm/runtime/riscv32.blood`, `riscv32_tests.blood`, `riscv32_builtins.blood:1-260` | APPROVE WITH NOTES |
| 4c | `compiler/llvm/runtime/riscv32_builtins.blood:261-522`, `wasm_math.blood` | CHANGES REQUESTED -> resolved |
| 5 | `compiler/drive_core/target.blood`, `target_tests.blood`, `toolchain/link_exec.blood`, `riscv_ld.blood`, `riscv_ld_tests.blood`, `link_apple.blood`, `link_toolchain.blood`, `musl.blood`, `why_summary.blood`, `drive/build/targets_tests.blood`, `drive/profile/static.blood`, `drive/profile/asm.blood` | APPROVE WITH NOTES |
| 6a | remaining small compiler diffs (asm gap, def, profile, toolchain, emit, llvm match arms/tests) | CHANGES REQUESTED -> fixed |
| 6b | `README.md`, `docs/README.md`, `docs/targets.md`, `docs/riscv32.md`, `examples/README.md`, `examples/riscv32/*`, `tools/docs-budget.tsv` | APPROVE WITH NOTES |

## Findings and dispositions

### Fixed in the change (no open blocker/high)

- High, `compiler/emit/libllvm.blood:1010-1014`: `pt.is_bare_metal()` switched
  Xtensa to static relocation. Gated static relocation and the RV32 LLVM
  triple override on `pt.is_riscv32()`; restores Xtensa PIC/IR-triple behavior.
- High, `compiler/llvm/ffi/cargs.blood:828`, `trampoline.blood:1163`,
  `trampoline_emit.blood:308`, `objc/block.blood:532`: bare-metal gates changed
  Xtensa `cbctx_chain`/continuation-node output. Gated on `target_is_riscv32`
  so Esp32s3 is unchanged.
- Medium, `compiler/llvm/runtime/libc.blood:66` and
  `compiler/emit/cdylib_header.blood:467-469`: bare-metal/freestanding gates
  changed Xtensa C-symbol and header behavior. Gated on `target_is_riscv32`.
- Medium, `compiler/emit/cc/stage.blood:352-358`: blank target fallback could
  resolve the host `Target`. Replaced with strict `Target.parse` for the
  `cc.target` fallback.
- Medium, `compiler/codegen/target_profile.blood` (`TargetSpec.errno`): RV32
  now uses `FreestandingStub`; ambiguous ABI-less `riscv32-...` triples are
  rejected in `parse_triple_checked` (requires `riscv32imac` or `riscv32imafc`).
- Medium, `compiler/drive_core/toolchain/riscv_ld.blood:138-148`: a
  `--linker-script` plus `-T` in link flags now fails with a clear error.
- Medium, `compiler/llvm/ffi/caggregate.blood`: variadic `f32` under `ilp32f`
  now takes two GPR slots (integer convention) instead of an FP slot.
- Medium, `compiler/llvm/ir.blood` (`target_uses_elf_pie_flags`): RV32 shards
  no longer get ELF PIC/PIE module flags (bare-metal static relocation).
- High review 4c, `riscv32_builtins.blood:351`: `__divdf3` calls
  `@__blood_wasm_udivmodti4`. Resolved: both definitions are emitted in the
  same `freestanding_rt_ir` module by `wasm_math.blood:658`; real RV32
  executable builds verified the link.
- Low, `compiler/drive_core/toolchain/link_exec.blood:831`: simplified
  redundant predicate to `plan.target.is_riscv32()`.
- Low, `compiler/codegen/simd_target.blood`: removed duplicate Riscv32 default
  arm; `compiler/llvm/ffi/*`: added one-line comments naming the bare-metal
  RISC-V reason.
- Low, docs: README wording, `docs/riscv32.md` example summary, docs-budget
  ordering.

### Accepted notes/ceilings

- `compiler/llvm/ffi/caggregate.blood` (`c_slots_abi_with`): ilp32f register
  allocation ceiling documented inline; whole-record fallback and 64-bit
  even-register alignment are not modeled. C ABI interop tests cover the
  normal ilp32/ilp32f shapes and fallback paths.
- `compiler/llvm/ir.blood` (`target_module_flags_ir`): keeps the
  `existing_flags` merge branch even though current standalone callers pass
  `None`; tests cover merged flags.
- `compiler/llvm/runtime/riscv32.blood` doc uses `__global_pointer$`; the
  linker script emits the same symbol through Blood's `$$` escaping and inline
  asm `$$$$` -> `$$` -> `$`. Verified by successful `ld.lld` links.
- `compiler/llvm/runtime/riscv32_builtins.blood`: 64-bit atomic helpers are
  single-hart fenced fallbacks, overridable by a multi-hart/RTOS strong layer.

## Tests and evidence

- `blood-dev` built from the merged tree.
- `riscv32_tests.blood` + `riscv_ld_tests.blood`: 3 picked, 3 passed.
- `target_profile_tests` + `target_tests`: 23 picked, 23 passed.
- `libllvm_tests` included in combined run: 69 picked, 69 passed, 9 Linux-only skipped.
- `cli_parse_tests.blood`: 85 passed.
- `drive/build/targets_tests.blood`: 24 passed.
- `examples/riscv32` built with `--target riscv32imac` and `--target riscv32imafc`:
  both `blood-dev build` ok; `llvm-readelf -h` shows `Machine: RISC-V`,
  entry `0x80000000`, flags `0x1` (RVC) and `0x3` (RVC, single-float ABI).
