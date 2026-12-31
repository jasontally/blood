# Architecture review 7 — rebase pureblooded-target onto Blood v0.0.26

Date: 2026-12-28
Reviewers: two fresh `opencode-go/claude-haiku-5-5#low` sessions, each given
`skills/blood/SKILL.md` lines 1-216.

## Verdicts

### Chunk A — target core port: APPROVE WITH NOTES

Files/ranges read: `compiler/codegen/target_profile.blood` 184-240, 380-530,
560-780, 900-1186; `compiler/ir/intrinsics.blood` 260-305, 485-500, 590-810;
`compiler/llvm/llvm_rt_glue.blood` 675-760; `compiler/llvm/runtime/freestanding.blood`
55-145, 405-545, 720-760.

Findings/resolution:
- Medium (unverified) `llvm_rt_glue.blood` FnAddr: `reg_home_ptr` returns a static
  `%arg_N` pointer for borrowed fn parameters and `""` for scratch homes; the
  fallback `%areg_N` is declared by `fn_allocas` on the scratch path. `~n`/`~p`
  are existing `emit_ir2` template placeholders. Demo target build now succeeds
  with the fix.
- Low `target_profile.blood:639`: comment said "all 20 targets" -> changed to
  "all 21 targets".
- Info checked: enum/ROWS order for `RtSliceMutFromParts` and target rows;
  Xtensa/TargetSpec/parser agreement; bare-metal/freestanding treatment;
  freestanding runtime word-copy libc on Esp32s3 and frame-pointer omission.
- Open question `RtInput.target`: canonical `xtensa-esp32s3-unknown`; demo build
  reached and linked through the Xtensa runtime.
- Open question `target_abi` on target rows: left false matching the vendored
  branch; no ABI-lowering path reads it for these private intrinsics.

### Chunk B — CLI/driver port: APPROVE WITH NOTES

Files/ranges read: `compiler/drive/cli_parse.blood` 90-100, 160-170, 645-760;
`compiler/drive/build/targets.blood` 305-370; `compiler/drive_core/target.blood`
45-215; `compiler/drive/cli/resolve.blood` 1210-1240; `compiler/drive/cli/run.blood`
1795-1820; `compiler/emit/cc/flags.blood` 35-60, 180-205, 235-260;
`compiler/diag/perf_alarms.blood` 50-78; `compiler/emit/libllvm/load.blood` 30-55;
`compiler/drive/profile/asm.blood` 470-490; `compiler/llvm/runtime/wasm_math.blood`
638-652.

Findings/resolution:
- Medium `flags.blood:243-254`: Xtensa `-mllvm -combiner-disabled` has a removal
  trigger (esp-clang/LLVM fix llvm/llvm-project#231056); fork issues are
  disabled so no local `compat: expires` debt issue can be filed. Kept as a
  toolchain workaround; remove when esp-clang carries the fix.
- Low `target.blood:57`: static heap was described as 64 KiB; actual runtime
  heap is 32 KiB. Fixed comment and related Xtensa runtime comments.
- Low `target.blood:129`: added `@budget(max_heap_allocs: 0)` to `Target.is_coff`.
- Info: linker-script duplicate checks are consistent; all new target-arch
  matches exhaustive.
- `run_target_refusal` (read by parent in `target.blood:218-224`) refuses Xtensa
  bare-metal `blood run` with the target name and build hint.

Validation after fixes: branch compiler built with installed Blood 0.0.26; sealed
std store built with 391 files; targeted compiler tests 153/153 passed; platform
runtime/drivers tests 43/43; demo tests 14/14; ESP32-S3 demo target build and
image link succeed on v0.0.26.
