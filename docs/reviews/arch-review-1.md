# Architecture review 1 — ESP32-S3 target primitives (`target` piece)

Reviewer: Claude Haiku 5.5 (`opencode-go/claude-haiku-5-5#low`), instructed to read the Blood
skill file. Scope: commit `7ae7f283` and follow-up fixes on branch `pureblooded-target`.

## Verdict

Initial verdict: **request changes** (no blockers, 4 high, 6 medium, 3 low). Follow-up commit
resolves the high/medium findings as below; remaining items are explicitly documented as
pending in `docs/pureblooded-target.md` and fail closed.

## Initial findings and resolution

- **High** `std/port.blood` `context_switch` did not check other-core use, bootstrap SP=0, or
  generation reuse. Resolved: bootstrap `saved_sp != 0` checked; other core current and
  deferred slots checked; user contexts carry a generation word (`slot+28`) in the handle;
  `context_switch` traps in ISR context.
- **High** `context_destroy` checked only current core, stale ids reusable. Resolved: generation
  checked, cleared slot keeps generation so stale handles cannot match; defer/other core checks.
- **High** `tick_timer_start` could enable CCOMPARE into an unset vector table. Resolved:
  `tick_timer_start` fails closed (`false`) until hardware vector dispatch lands; docs state
  the gap. `irq_register` likewise records the table but returns `false` (fail closed).
- **High** contract doc claimed ISR exit consumes deferred switch and dispatch calls handlers.
  Resolved: contract text and Status section rewritten to state that ISR entry/exit dispatch,
  deferred-switch consumption, and cross-core send are pending; fail-closed behavior documented.
- **High (process)** missing review record. Resolved: this file.
- **Medium** `set_root` race with ISR. Resolved: masks interrupts across slot claim/store.
- **Medium** `context_switch` ISR guard. Resolved: traps in ISR context; deferred id only via
  `context_request_switch_from_isr`.
- **Medium** hard-coded 240 MHz tick reference. Resolved by fail-closed tick start; the 240 MHz
  reference remains documented for the future implementation.
- **Medium** `irq_register`/`irq_enable` claimed live dispatch. Resolved: `irq_register` returns
  `false`; docs disclose that INTENABLE only masks and peripheral routing belongs to the
  interrupt-matrix owner.
- **Medium** `send_crosscore_yield` returned true on current core without action. Resolved:
  always `false` until a cross-core hook/vector exists.
- **Medium** doc drift: `ClockSource`/`IrqSource` absent; SpecialReg list; bootstrap ids; tick
  source fixed. Resolved: docs updated to match code.
- **Medium** no `*_tests.blood` for port logic. Partially addressed: compiler tests cover new
  intrinsics/rows, `@section` codec/resolve, Xtensa runtime helpers (incl. clang object
  compile); target ELF + staticlib probes cover compile/link. On-device port tests remain
  pending with the hardware ISR dispatcher and are listed in the doc.
- **Low** unused `TargetOpKind.RootSlice` LLVM arm. Resolved: removed; `target_root_slice`
  lowers to `CellLoad` over the root slot's slice descriptor.
- **Low** `special_read(.Intclear)` traps; `special_write(.Ps)` documented.
- **Low** non-Xtensa trap behavior not exercised by review. Retained as documented behavior
  (LLVM lowering emits `llvm.trap; unreachable` for non-esp32s3).

## Additional fixes during gate

- LLVM attribute order for `@section`: attribute group now precedes `section "..." [align 64]`.
- Unit-returning target ops (`irq_restore`, `special_write`, `context_switch`, `halt`) define
  their unit result so fastcc `i8` returns are valid; `halt` emits `call noreturn` then unit
  value instead of an unreachable mid-block.
- 64-bit pure-IR divide/mod helpers (`__udivdi3`, `__umoddi3`, `__divdi3`, `__moddi3`,
  `__udivmoddi4`) added to the Xtensa runtime so standalone ELF links do not require libgcc.

## Verification run

- `/tmp/blood-dev check std/port.blood std/target.blood` and changed compiler files: ok.
- `lint std/port.blood std/target.blood` and changed compiler/std files: 0 new actionable
  findings (existing repo advice only).
- Tests: `compiler/ir/intrinsics_tests.blood` (ROWS parity), `compiler/codec/tests/codec_function_tests.blood`
  and `compiler/resolve/items_more_tests.blood` (`@section`), `compiler/llvm/xtensa_runtime_tests.blood`
  (runtime helpers + Espressif clang object compile): pass.
- Probe (`/tmp/portprobe.elf`, `/tmp/libportprobe.a`) uses `@section`, roots/contexts, special
  regs, 64-bit division, halt: target ELF and staticlib build ok with `/tmp/blood-dev` +
  `/tmp/stdstore-pureblooded`.
