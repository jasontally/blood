# Architecture review 20 — RISC-V runtime/port reuse refactor (shared constants, exit hook, QEMU CLINT/PLIC helpers)

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session; first pass on `4de5ae113`, then re-review on fix `fde78c57b`). Final verdict: **APPROVE WITH NOTES**.

Files/ranges read:
- `compiler/llvm/runtime/riscv.blood` (all, lines 1–20)
- `compiler/llvm/runtime/riscv32.blood` lines 33–36, 304–345, and fix hunks
- `compiler/llvm/runtime/riscv64.blood` lines 44–50, 233–390, and fix hunks
- `std/port.blood` lines 63–136 (port modes + PLIC/CLINT helpers), 467–580 (`irq_register`/`enable`/`disable`), 601–720 (`tick_timer_start`/`stop`)

Findings and resolution:
- High (first pass): `port_plic_enable` called `port_plic_source_setup(core, source, 1)` and overwrote the source priority on every `irq_enable`. Fixed in `fde78c57b`: priority is written only by `irq_register` (`port_plic_set_priority`); `irq_enable` sets the PLIC enable bit, per-context threshold 0, and `mie.MEIE`. Re-review confirms fixed on both wide RV64 and RV32 virt paths.
- Low (first pass): `irq_register` wrote the PLIC threshold at register time. Fixed; threshold is enabled only by `irq_enable`.
- Low (first pass): RV32 `tick_timer_stop(core)` now disarms `mtimecmp[core]` instead of always hart 0 (core is 0 on RV32 virt; latent bug fixed). Confirmed.
- Note (re-review): `port_virt_tick_disarm` also cleared `mie.MTIE` on the calling hart when `core` was another hart. Fixed to clear MTIE only when `core == core_id()` (commit after review).
- Nit: double blank lines left by removed exit hooks cleaned in `riscv32.blood` and `riscv64.blood`.
- Checked no issue: CLINT/PLIC constants match previous literals; a single exit hook remains in `riscv.blood` and both runtimes call it; ESP32-C6 `PortMode 1` and Xtensa paths unchanged; tick slot offsets and MTIE/MEIE bits match previous code.

Author verification: compiler rebuilt; `blood check` on runtime and std/port ok; `blood test compiler/llvm/riscv32_tests.blood compiler/llvm/riscv64_tests.blood` 6/6; QEMU probes PASS: RV64 single 22/22, RV64 SMP 5/5, RV32 imafc 22/22, RV32 imac 22/22. No open blocker/high findings.
