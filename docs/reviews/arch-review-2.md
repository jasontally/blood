# Architecture review 2 — Xtensa vectors, contexts, core1, linker and soft-float (`target` piece)

Reviewer: Claude Haiku 5.5 (`opencode-go/claude-haiku-5-5#low`), instructed to read
`~/.blood/default/share/skill/SKILL.md`. Scope: commits `c0ea7a23`, `1512e9e2`, and
`ea6574e0` on branch `pureblooded-target` (base `94f48134`).

## Verdicts

- `c0ea7a23` (IRAM vector/ISR dispatch, syscall contexts + deferred ISR switch,
  `start_core1`, split IRAM/DRAM linker, `target_start_core1` intrinsic,
  `--linker-script` propagation): **Approve** after follow-up clarification, no
  blocker/high findings.
- `1512e9e2` (pure-IR soft-float/compiler-rt helpers: `__divsf3`,
  `__floatundisf`, `__fixunssfdi`, `sqrtf`, `__ieee754_sqrtf`, `__errno`):
  **Approve**, no blocker/high findings.
- `ea6574e0` (runtime reserve shrink, literal/iram1 ordering, default linker full
  SRAM map, indirect core1 restore jump, docs): **Approve**, no blocker/high findings.
- `e9105509` (ESP32-S3 word-aligned `memcpy`/`memmove`/`memset` fast paths, test
  assertions): **Approve**, no blocker/high findings.

## Findings and resolutions

### c0ea7a23

- **Medium** `std/port.blood:407` — reviewer initially asked for a core1 double-start
  guard. Resolved: `__blood_xtensa_start_core1` in `compiler/llvm/runtime/xtensa.blood`
  checks `@__blood_xtensa_core1_started`, returns 0/false when already started, and
  sets it before releasing APPCPU via `SYSTEM_CORE_1_CONTROL_1/0`; `std.port.start_core1`
  also rejects callers on core 1. Verified by code and device probe.
- **Medium** `xtensa.blood` `push_xtensa_isr_dispatch` / `std/port.blood`
  `context_request_switch_from_isr` — deferred-slot synchronization reviewed. Resolved:
  dispatcher clears the deferred slot before switching, validates ids 1..111 and
  nonzero target SP, stores the interrupted frame SP in the current context slot,
  and writes the target raw id into the per-core current slot. Verified on hardware:
  `capture_isr.bin` `DEFERRED PASS`; RTOS probe4/probe5.
- **Medium** `xtensa.blood` `.Lentry*` window-spill path — resolved: SPILL_ALL_WINDOWS
  runs with `sp` advanced to the interrupted SP (frame tail reserved as spill area),
  matching the Xtensa ABI; hardware probe `capture_isr.bin`
  (`SWITCH BACK MAIN PASS`, `SWITCH RESUME PASS`) exercises the path.
- **Medium** frame/port-block offsets — cross-checked against `std/port.blood`
  (`XT_F_*`, `XT_PB_*`); device probes exercise roots, contexts, tick and IPIs.
- **Low** `xtensa.blood:189` ISR stacks — buffer was 32 KiB with two 16 KiB slices;
  reviewer noted size intent. Resolved in `ea6574e0`: per-core slice is 4 KiB (8 KiB
  total) after memory-fit review; buffer size and slice shift match.
- **Low** `docs/pureblooded-target.md` — docs now label on-device claims with probe
  log names and paths; host-only checks are distinguished.

### 1512e9e2

- **Medium** `compiler/llvm/xtensa_runtime_tests.blood:44-49` — reviewer asked for the
  bit-exact host check to live in the repo or be logged as a gap. Resolution: runtime
  tests assert all soft-float definitions and the Espressif Clang test compiles the
  full runtime IR to an Xtensa object; a host C harness (div/sqrt/u64<->f32 vectors,
  `bad=0`) was executed during development. The C harness is not kept as permanent
  repo tooling; this verification gap remains documented here.
- **Medium (open, recorded)** `compiler/llvm/xtensa_runtime_tests.blood:28-66` — the
  word-loop `memcpy`/`memmove`/`memset` exhaustive host harness (offsets 0..7, sizes
  0..69, overlap matrix, `bad=0`) was run outside the repo; the committed test checks
  emitted word-loop patterns and Xtensa object compilation, not executed copy results.
  This verification harness gap is documented here and not hidden; host harness
  results are recorded in this review entry for `e9105509`.
- **Low** `xtensa.blood:965` — `__errno` is one global cell, not per-task/per-core;
  acceptable for the current single-errno use; documented in the helper comment/doc.
- **Low** `xtensa.blood` `__fixunssfdi` — does not set FP exception flags; returns
  `UINT64_MAX` for NaN/infinity as documented; not relied on by the target probes.
- **Low** `freestanding.blood:151` — `llvm.ctlz.i64` declaration deduped through
  `ensure_rt_decl`; Xtensa IR object compile succeeds without duplicate declaration.

### ea6574e0

- **Medium** WorldFLIP app memory fit — runtime reserves reduced: heap 64K->32K, ISR
  stacks 32K->8K total, core1 stack 32K->8K, emutls arena 16K->4K; default linker
  expanded to full IRAM `0x70000` / DRAM `0x68000` and 32K stack reserve, stack top
  `0x3FCF0000`.
- **Medium** range/relocation — `.literal*` precedes `.iram1.text` precedes `.text`;
  core1 boot uses `movi a3, __blood_xtensa_restore_entry; jx a3` to avoid a
  `R_XTENSA_SLOT0_OP` out-of-range direct jump. WorldFLIP standalone app links with the
  default target script (`ok: built worldflip.main -> /tmp/wf-app.elf`).
- Folded low findings from review 2 resolved above.
- **Low (recorded)** `xtensa.blood:164, 419-432, 1000` — residual review asks to
  document stack margins and emutls overflow behavior: `docs/pureblooded-target.md`
  now notes 4 KiB/per-core ISR and 8 KiB core-1 stacks are unmetered (probes fit, no
  guard page), and emulated-TLS overflow traps via `llvm.trap` rather than wrapping.
  The 1512e9e2 medium host-harness gap is recorded above.

## Verification run

Host gates with `/tmp/blood-dev` (rebuilt from `ea6574e0`) and clean
`/tmp/stdstore-pureblooded`:

- `check std/port.blood std/target.blood` plus all changed compiler files: ok.
- `test compiler/ir/intrinsics_tests.blood compiler/llvm/xtensa_runtime_tests.blood
  compiler/drive_core/toolchain/xtensa_ld_tests.blood`: 22 passed.
- `test -k 'preserves --linker-script' compiler/emit/cc_tests.blood`: 1 passed.
- `lint` on changed files: no actionable findings in changed files (only pre-existing
  `unwired_export` warnings and one `needless_clone` advice in existing test line).
- Hardware (logs in `/private/var/folders/vc/fqdr_ztd7h7g6l5tl1sdzh5m0000gn/T/opencode/target-hwprobe/`):
  `capture_full.bin` (startup/strings/recursion `RECSUM=465`), `capture_isr.bin`
  (`TICK ISR PASS`, `DEFERRED PASS`, syscall switch resume), `capture_core1.bin`
  (`CORE1_READY PASS`, `TICK1 PASS`, `SEND1 PASS`, `IPI1 PASS`); RTOS probe4/probe5
  and combined SMP probe passed on the same compiler/store build.
- WorldFLIP check: `BLOOD_STD_STORE=/tmp/stdstore-pureblooded /tmp/blood-dev build
  --target esp32s3 --opt=z worldflip.main -o /tmp/wf-app.elf` -> ok with default script.
