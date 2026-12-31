# Architecture review 5 — v0.0.25 target rebase: mutable slices, pinned roots, soft-float-free f32 trig

Scope: uncommitted target-branch changes on `pureblooded-target` after rebase onto
Blood `v0.0.25`. Four fresh `opencode-go/claude-haiku-5-5#low` reviewer sessions
were given disjoint chunks and the skill file.

## Verdicts

- **Chunk A** (`compiler/ir/facts.blood`, `compiler/ir/intrinsics.blood`,
  `compiler/cfg/emit_bir_ops/intrinsics.blood`, `compiler/own/plan/s2_prune/xfer.blood`):
  **APPROVE WITH NOTES**. Files/ranges read: `facts.blood:102-106`;
  `intrinsics.blood:159-162,442-445,528-531,547-552,583-595,617-625,676-680,886-890`;
  `cfg/emit_bir_ops/intrinsics.blood:82-85,676-680`; `s2_prune/xfer.blood:411-415`.
  Notes: `Pinned` producer is in other reviewed chunks; hand-maintained `ROWS` length
  is consistent with the build.
- **Chunk B** (`compiler/own/sig/bodiless.blood`, `summary.blood`, `paths.blood`,
  `widen.blood`, `join.blood`, `closure.blood`, `check/closures.blood`,
  `mode/solve.blood`): **APPROVE WITH NOTES**. Findings:
  - Medium `summary.blood:280-286`: `sg_hands_out_mut` moved the `handle is .View`
    guard after the new `ScopedCell` check. **Fixed**: restored the guard before the
    loop; rebuilt and recompiled WorldFlip (`ok: built worldflip.main`).
  - Medium `bodiless.blood:148` vs `:164`: `RtSliceMutFromParts` is not given
    `OriginSource.Pinned`. **Resolved as intentional**: it is a `views_first` row
    borrowing operand 0 (`OriginSource.Storage`), unlike pinned roots/MutAt.
- **Chunk C** (`compiler/own/flow/loans.blood`, `slots.blood`, `step.blood`,
  `tasks.blood`, `plan/borrows.blood`, `lent.blood`, `check/refills.blood`):
  **APPROVE WITH NOTES**. Findings:
  - Medium `check/refills.blood:885-886`: the pinned-slice `ScopedCell` pair
    exemption lacked a reason/ceiling comment and a dedicated runtime test.
    **Addressed**: named the ceiling in the comment (single root loan for header
    and element slots; revisit if roots become multi-slot). The pinned-root path is
    exercised by the target WorldFlip build, which failed before and builds cleanly
    after.
  - Low `flow/loans.blood:174-190`: doc comments were misattached by helper
    insertion. **Fixed**: restored the `flow_seed_source` comment and documented
    both pinned helpers.
- **Chunk D** (`std/ffi/ptr.blood`, `std/math/trig.blood`,
  `world-flip-blood-esp32/blood/firmware.blood:1000-1120`,
  `world-flip-blood-esp32/blood/blood-lint.json`): **APPROVE WITH NOTES**.
  - Medium `std/math/trig.blood:16,35,54,153-298`: bare-metal f32 fast path was
    not covered by host tests. **Fixed**: added `std/math/trig_tests.blood`
    comparing `sin_fast32`/`cos_fast32`/`sin_cos_fast32` against the widened path
    on small, boundary, large, negative, zero, NaN and infinity inputs.
  - Low `trig.blood:16,35,54`: runtime `target_os()` branch; left as-is (constant
    folds at codegen; hardware fps unaffected).
  - Low `ptr.blood:101-103`: consistent; no action.
  - Low `firmware.blood:1058,1075`: ordering and close paths correct; no action.
  - Info `blood-lint.json`: reason key removed for v0.0.25 schema; no action.

## Verification

- Compiler self-build: `blood build --dev blood.drive.main -o /tmp/blood-dev-try15`.
- Store: 390 files sealed in `/tmp/stdstore-try26`.
- Host tests: `std/math/trig_tests.blood`, `std/ffi/ptr_tests.blood`,
  `std/math_tests.blood` — 45 passed, 0 failed.
- Compiler own: `held_tests`, `mut_slice_tests`, `split_at_mut_tests`,
  `element_ownership_tests` — 83 passed; `target_tests`,
  `xtensa_runtime_tests` — 17 passed.
- Target: WorldFlip esp32s3 `--opt=s` build succeeded with final compiler/store.
