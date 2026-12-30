# Architecture review 12: C6 SYSTIMER/PLIC interrupt tick and preemptive RISC-V switch

Fresh Haiku 5.5 reviews (`opencode-go/claude-haiku-5-5/low`):

1. `compiler/llvm/runtime/riscv32.blood` lines 1-377: CHANGES REQUESTED.
   HIGH: Riscv32Imafc FP registers were not saved in the 128-byte frame.
   LOW: PLIC special write offsets/mie replacement undocumented; literal 111;
   +/-1 MiB vector `j` range undocumented; dead extra_attrs assignment.
2. `std/port.blood` lines 165-195, 384-475 + `llvm_rt_glue.blood`
   lines 720-735, 808-820 + `riscv32_tests.blood` lines 45-70, 165-211 +
   PureBloodedRTOS changes: APPROVE WITH NOTES. Low: comment line mismatch
   (fixed), tick_timer_stop leaves SYSTIMER clock/counter running (documented),
   hz range handled by tick_timer_start returning false/assert trap.
3. Re-review of `riscv32.blood` lines 1-395: CHANGES REQUESTED. HIGH:
   context_switch/interrupt entry still allocated `-128` while FPU saves went
   to 272-byte frame; tests did not check allocation size. Fixed both to
   `${frame_bytes}`, added imafc tests `addi sp, sp, -272` / `addi sp, sp, 272`
   and imac `-128`. Also addressed prior notes: frame_bytes 272 with FP
   (f0-f31 at 128..252, fcsr at 256); header documents PLIC IDs/mie/vector
   range; dead extra_attrs removed.
4. Final focused re-review of `riscv32.blood` lines 70-270 and
   `riscv32_tests.blood` lines 165-219: APPROVE WITH NOTES. HIGH fixed;
   frame arithmetic/packing/restore offsets checked. Low notes: add symmetric
   imac restore assertion; tests do not assert zeroing count (not blockers).

Changes:
- `compiler/llvm/runtime/riscv32.blood`: unified 128-byte integer / 272-byte
  FPU frame (ra, tp, t0-t6, s0-s11, a0-a7, mepc, mstatus; FP f0-f31+fcsr on
  imafc); context_prepare/context_switch/restore_frame/mret; 256-byte aligned
  `.vectors` table (32 4-byte `j` entries, exception entry 0, interrupt entry
  1..31); `_start` installs mtvec (`table|1`); pure-IR dispatcher sets port ISR
  flag, handles tick line 2 (clears SYSTIMER_INT_CLR 0x6000A06C, calls tick
  handler) and generic IRQ handlers, and performs deferred context switch at
  ISR exit; special_read/write map mstatus, Ccount 0x7e2, PLIC status/enable/
  clear and PortMode; write 7 updates PLIC enable + mie CSR; @llvm.used keeps
  asm-referenced runtime symbols.
- `compiler/llvm/llvm_rt_glue.blood`: FnAddr emission uses fresh_tmp for
  `%fna_~n` (fixes duplicate `%fna_0` when a function has two fn addresses,
  as tick_timer_start now does for both targets).
- `std/port.blood`: RISC-V tick_timer_start/stop configure C6 SYSTIMER target0
  periodic 16 MHz and PLIC CPU line 2 (source 57, priority 1, level, threshold
  0, enable via special_write so mie is set); stop disables target0/PLIC and
  leaves clock/counter for Time.C6; watermark uses 128-byte RISC-V frame.
- `compiler/llvm/riscv32_tests.blood`: added CPass.Array arm (unblocks file)
  and runtime assertions for vectors/mtvec/mie/dispatcher/FPU 272-byte frame.

Evidence:
- `blood-dev-new9 test --frozen compiler/llvm/riscv32_tests.blood`: 3/3.
- `check` ok; lint 0 findings.
- Hardware C6 rv32imac probe built by this runtime: two equal-priority
  spinning tasks + delayed higher-priority task print TASK_A, TASK_B,
  TASK_W each once (time slicing + delay wake preemption), panic=0; no
  cooperative poll remains in PureBloodedRTOS.
- riscv32imafc hello builds to ELF with 64 flw/fsw/csrw-fcsr instructions.
