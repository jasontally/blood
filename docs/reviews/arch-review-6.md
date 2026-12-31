# Architecture review 6 — root-vouched owned memory slices

Date: 2026-12-28
Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh review of `std/mem.blood`
lines 88-223 and `std/mem_tests.blood` lines 505-554, guided by the skill file).

## Verdict: APPROVE

The first review requested changes on the slice wrappers and the unexecuted test.
Both were fixed and re-reviewed with the project toolchain:
`BLOOD_STD_STORE=0 .../btools/blood-dev test std/mem_tests.blood` ->
`picked=25 executed=25 passed=25 failed=0 skipped=0 refused=0`.

Findings resolved:
- High: `OwnedMemory.u8_slice`/`i32_slice`/`u32_slice` now pass `mut m` to the
  `from { m }` intrinsics, so the returned writable slice cannot alias a shared
  borrow of the handle.
- Medium: word slices require `m.base % 4 == 0 && m.bytes % 4 == 0`; the
  `m.bytes / 4` length matches. `u8_slice` needs no alignment requirement.
- Medium: the new test runs and exercises `u8_slice`, `u32_slice` and
  `i32_slice` reads/writes under the capability layer.
- Low: zero-base provenance note and marker comment are present.

Files/ranges read:
- `std/mem.blood`: 88-223
- `std/mem_tests.blood`: 505-554
- `/Users/jtally/.blood/default/share/skill/SKILL.md`: 1-219
