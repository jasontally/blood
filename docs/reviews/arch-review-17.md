# Architecture review 17 — RV64 freestanding allocator, libc primitives, and vector header

Reviewer: `opencode-go/claude-haiku-5-5#low` (follow-up fresh session after an INCOMPLETE first pass). Verdict: **APPROVE WITH NOTES**.

Files/ranges read:
- `compiler/llvm/runtime/freestanding.blood` lines 498–683 (`push_freestanding_alloc_globals64`, `push_freestanding_allocator64`, `push_freestanding_libc_primitives64`)
- `compiler/llvm/runtime/riscv64.blood` lines 170–275 (save/restore vector helpers and `context_prepare` fresh-task vector header init)

Findings:
- Fresh vector header (previous medium): verified. `context_prepare` initializes the header at `align_down(sp - 32*vlenb - 32, vlenb) + 32*vlenb` with `vtype=0` (e8,m1), `vl=vlenb` (VLMAX), `vcsr=0`; matches `rv64_save_vec`/`rv64_restore_vec` and does not overlap the GPR frame. No finding.
- Allocator alignment, sorted free-list coalescing, `realloc` failure semantics, and `calloc` overflow check: no blocker or high findings.
- Low, `freestanding.blood` `realloc` in-place shrink: keeps the whole block (correct, wastes space); grow copies full block payload (`sz - 16`) rather than user size (safe, copies slack). No action required to ship.
- `riscv64_int_agg` coercion was outside this read range; author verified against clang-23 RISC-V LP64/LP64D IR (i8/i16/i32/i64 for 1/2/4/8-byte structs).

Author verification: `blood check` ok; `blood test compiler/llvm/riscv64_tests.blood` 3/3; QEMU RV64 RTOS probe PASS 21/21 on riscv64imafdcv at vlen=256 and vlen=512.
