# Architecture review 14 — Blood 0.0.29 port of riscv-port

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read:
- `compiler/emit/libllvm.blood` 990-1040
- `compiler/drive/build/targets_tests.blood` 1105-1180
- `compiler/drive_core/toolchain/link_apple.blood` 420-470 (plus grep of 470-520)
- `compiler/drive_core/target.blood` 140-146, 188-190, 224 (grep)
- `compiler/codegen/target_profile.blood` 401, 518, 526 (grep)
- 0.0.29 skill file lines 1-200.

Findings:
- Low, `compiler/emit/libllvm.blood:990-1000`: comment said bare-metal RISC-V for a rule that matches all 32-bit RISC-V. Fixed comment wording.
- Low, `compiler/emit/libllvm.blood:1017-1018`: reviewer asked to confirm `make_machine` passes the backend triple. Fixed: it now passes `llvm_triple` (the v0.0.28 branch behavior), not `o.triple`.
- Low, `compiler/drive_core/toolchain/link_apple.blood:500-501`: `target.is_elf()` covers bare-metal and RISC-V; verified in `target.blood:140-142`. No code change.

Verification after fixes: rebuilt riscv fork compiler; riscv32+riscv_ld tests 6/6 passed; freestanding+xtensa_runtime+xtensa_ld+target_tests 24/24 passed; ESP32-C6 device build rechecked with rebuilt compiler.
