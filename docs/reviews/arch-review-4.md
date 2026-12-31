# Architecture review 4 — non-ESP32 target-op lowering placeholder

Reviewer: `opencode-go/claude-haiku-5-5#low` (prior generic-model review sessions).
Scope: `compiler/llvm/llvm_rt_glue.blood` emit_target_op.

## Verdict: APPROVED FIX (host test evidence)

Non-ESP32 targets emit trap/unreachable for target ops; they now first define
the result SSA placeholder (`i8` for unit-return ops IrqRestore/SpecialWrite/
ContextSwitch/Halt/Syscall, `i32` otherwise), preventing later unit-return
lowering from referencing an undefined `%r`. Rebuilt `/tmp/blood-dev-new` and
sealed `/tmp/stdstore-pureblooded-new`; all 26 ESP32S3 tests pass, including the
previously lowering-failing pending-source dispatch/ack lifecycle tests.
