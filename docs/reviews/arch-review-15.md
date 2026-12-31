# Architecture review 14 — Blood 0.0.29 port of pureblooded-target

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read:
- `compiler/drive/build/targets.blood` 360-445
- `compiler/drive_core/workspace/manifest/parse.blood` 15-105
- `compiler/drive_core/link_policy.blood` 135-155
- `compiler/emit/cc_digest.blood` 80-145
- `compiler/llvm/ffi/caggregate.blood` 410-420
- `compiler/llvm/ir.blood` 55-105
- 0.0.29 skill file lines 1-150.

Findings:
- Low, `compiler/drive/build/targets.blood:360-363`: comment implied `--linker-script` applies to static archives. Fixed the comment to state executables only (commit after review).
- Low, `compiler/drive/build/targets.blood:372-384`: reviewer asked whether an unparseable target is rejected elsewhere. Yes: the target parse/triple resolution path refuses invalid targets before any link, and targeted CLI/target tests cover it.
- Open question resolved by author, `compiler/llvm/ffi/caggregate.blood:410-420`: `CPass.Array` needs no prezero. `compiler/llvm/ffi/caggregate.blood:83-85` builds the register array type over all bytes, and lines 449-463 store the full returned array then memcpy exactly `a.size` bytes, so no destination byte is left unwritten. No code change.

Verification: bootstrapped compiler built; targeted tests passed: cfg 27/27, intrinsics 45/45, freestanding+xtensa+wasm_rt 19/19, mem+xtensa_ld+targets_tests 58/58, manifest+link_policy 106/106, caggregate 29/29.
