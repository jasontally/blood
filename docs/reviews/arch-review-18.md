# Architecture review 18 — RV64 SMP, per-hart CLINT/PLIC, and secondary-hart startup

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh sessions: 66d76390f review, then 7e1d34b25 re-review). Final verdict: **APPROVE WITH NOTES**.

Files/ranges read:
- `compiler/llvm/runtime/riscv64.blood` lines 220–300 (secondary `_start`, `__blood_riscv_start_core1`), 300–460 (interrupt entry and `__blood_riscv_isr_dispatch`), and fixed lines 233–238, 418–432
- `compiler/llvm/llvm_rt_glue.blood` StartCore1 arm (~785–792)
- `std/port.blood` lines 51–60 (RV64 layout constants), 76–84 (`port_mmio_write64`), 461–510 (IRQ/PLIC), 537–545, 617–620 (tick guards), 661–684 (cross-core), 714–719 (`start_core1`)
- `docs/riscv64.md` lines 53–63

Findings and resolution:
- High, `riscv64.blood` secondary `_start`: `csrc mie, t1` cleared a symbol-address mask instead of MSIE. Fixed by `li t1, 8` immediately before `csrc mie, t1` (7e1d34b25); re-review confirms.
- Medium, `std/port.blood`: `core >= 2` guards vs docs saying up to 8 harts. Fixed by documenting 8 reserved slots with PureBloodedRTOS using 2 cores (hart 0/1), waking only hart 1, and keeping `core >= 2` guards; re-review confirms consistency.
- Low, `port_mmio_write64`: fixed to write high all-ones, low, then final high so CLINT `mtimecmp` never sees a transient early deadline.
- Low, `start_core1` once-guard: fixed with a volatile load/store check; re-review notes this is not an atomic CAS, acceptable for the single-caller boot path (upgrade to CAS if multiple harts ever call it).
- Low (re-review): harts 2–7 remain parked; docs state this.

Verification (author): compiler rebuilt; `blood check` on compiler/llvm, compiler/codegen, compiler/drive_core, compiler/emit, compiler/ir, std/port, std/target, std/hw = ok; `blood test compiler/llvm/riscv64_tests.blood` 3/3; QEMU single-hart probe PASS 22/22 on riscv64imafdcv at vlen=128/256/512 and rva23u64; 2-hart SMP probe PASS 5/5 on riscv64imafdc and riscv64imafdcv (vlen=256, rva23u64). No open blocker/high findings.
