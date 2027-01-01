# Architecture review 21 — SifiveU machine selection and 1 MHz CLINT timebase

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh session). Verdict: **APPROVE WITH NOTES**.

Files/ranges read (commit `c47cd7f9e`):
- `std/port.blood` lines ~73–101 (`Machine`, `port_machine_addr`, `select_machine`, `current_machine`) and ~135–140 (`port_virt_tick_arm`)
- `docs/riscv64.md` lines 47–55

Findings and resolution:
- Medium, `std/port.blood` `select_machine`: `.SifiveU` on RV32 wrote code 2 to port_block+5752, which the RV32 runtime treats as C6 (it only distinguishes 0 and 1). Fixed: RV32 `.SifiveU` now fails closed with `assert false`; docs state RV32 sifive_u is not implemented (commit after review).
- Low, `current_machine`: on RV64 `.Esp32C6` writes 0 and `current_machine` returns `QemuVirt` because of `|| port_wide()`. Documented that `.Esp32C6` is ignored on RV64 (which defaults to QEMU virt) (commit after review).
- Notes checked: RV64 unselected default (word 0 → QemuVirt) and RV32 default (word 0 → C6) are correct; 10 MHz QEMU virt timing unchanged; ESP32-C6 path unchanged.

Author verification: `blood check` on std/port ok; QEMU PASS: RV64 virt single 22/22, RV64 virt SMP 5/5, RV32 imafc/imac 22/22, QEMU sifive_u single 22/22 and 2-hart SMP 5/5 (`riscv64imac`, `-cpu sifive-u54`).
