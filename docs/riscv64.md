# Bare-metal 64-bit RISC-V (`riscv64imac`, `riscv64imafdc`, `riscv64imafdcv`)

Blood cross-compiles bare-metal 64-bit RISC-V ELF executables and static archives from macOS or
Linux using LLVM and `ld.lld` (no cross-GCC). The default memory map is QEMU `virt` RAM at
`0x80000000`, and the compiler uses the `medany` code model so `auipc` addressing reaches it.

## Targets

| Short name | Triple | ISA & ABI | Notes |
| --- | --- | --- | --- |
| `riscv64imac` | `riscv64imac-unknown-none-elf` | RV64IMAC / `lp64` soft-float | soft-float compiler-rt builtins |
| `riscv64imafdc` | `riscv64imafdc-unknown-none-elf` | RV64IMAFDC / `lp64d` | hardware `f32`/`f64` |
| `riscv64imafdcv` | `riscv64imafdcv-unknown-none-elf` | RV64IMAFDCV / `lp64d` | vector 1.0 (`+v,+zvl128b`) |

Short names, three-part triples (`riscv64imafdc-none-elf`), and four-part triples
(`riscv64imafdcv-unknown-none-elf`) are accepted. An ABI-less `riscv64-...` triple is refused.

## Host prerequisites and QEMU

Homebrew `llvm`, `lld`, and `qemu` on macOS (or the distribution equivalents on Linux):

```sh
brew install llvm lld qemu
export PATH="$(brew --prefix llvm)/bin:$(brew --prefix)/bin:$PATH"
```

```sh
(cd examples/riscv64 && blood build --target riscv64imafdc . -o /tmp/rv64.elf)
qemu-system-riscv64 -M virt -bios none -nographic -kernel /tmp/rv64.elf -cpu rv64

(cd examples/riscv64 && blood build --target riscv64imafdcv . -o /tmp/rv64v.elf)
qemu-system-riscv64 -M virt -bios none -nographic -kernel /tmp/rv64v.elf -cpu rv64,v=true,vlen=256
```

`blood run --target riscv64...` is refused with guidance to use QEMU. The examples use the
NS16550 UART at `0x10000000` and the SiFive test finisher at `0x00100000` for output and exit.

## Runtime and memory contract

The freestanding runtime (`compiler/llvm/runtime/riscv64.blood`) uses the same linker symbols as
RV32 (`__global_pointer$`, `__stack_top`, `__data_*`, `__tdata_*`, `__tbss_*`, `__bss_*`,
`__blood_heap_start`, `__blood_heap_end`). `_start` in `.text.init` initializes `gp`, `sp`, `tp`,
installs a 32-entry vectored `mtvec` table, copies `.data`/`.tdata`, zeroes `.tbss`/`.bss`,
enables `mstatus.FS` (and `mstatus.VS` on `riscv64imafdcv`), calls `main`, then
`__blood_bare_metal_exit`. The 64-bit allocator uses a 16-byte-aligned header and an
address-ordered coalescing free list.

## `std.target` / `std.port` (RTOS ports)

- `PortMode` reads `2`. `irq_save`/`irq_restore` mask `mstatus.MIE`; `core_id` reads
  `mhartid`. `std.port.select_machine(.SifiveU)` selects the QEMU `sifive_u` machine and
  `.MicrochipIcicle` selects QEMU `microchip-icicle-kit` (same CLINT/PLIC addresses, 1 MHz
  CLINT timebase instead of 10 MHz; default/`.QemuVirt` is 10 MHz). `.Spike` selects QEMU
  `spike` (10 MHz CLINT, HTIF console, no PLIC). `.K230` selects QEMU `k230` (ACLINT at
  `0xF04000000`, PLIC at `0xF00000000`, UART0 `0x91400000` on PLIC source 16, 10 MHz
  ACLINT timebase; pass the ELF as `-bios`, linked at `0x08000000` by
  `PureBloodedRTOS/apps/QemuK230Probe/k230.ld`, to start directly in M-mode without
  OpenSBI or a DTB; its ns16550 UART0 has 4-byte register stride). `.MilkvDuo` selects
  QEMU `milkv-duo` (T-Head C906; 64 MiB RAM at `0x80000000`, PLIC `0x70000000` with UART0
  source 44, ACLINT `0x74000000` at 10 MHz, DesignWare UART0 `0x04140000` stride 4; boot
  with `-bios none -kernel` and
  `PureBloodedRTOS/apps/QemuMilkvDuoProbe/milkv_duo.ld`). `.RiscvServerRef` selects QEMU
  `riscv-server-ref` (ACLINT mtimer at `0x02000000` with mtimecmp `+0` and mtime `+0x7FF8`,
  no PLIC, NS16550 at `0x10000000`, 10 MHz timebase; boot with `-bios none -kernel` and
  the default 128 MiB linker script). `.TtAtlantis` selects QEMU `tt-atlantis` (boot at
  `0x0` via `-bios`, ACLINT mtimer `0xa2180000` with mtime `+0`, mtimecmp `+0x8000`, 1 GHz
  timebase, UART1 `0xd4110000` stride 4, no PLIC). `.XiangshanKunminghu` selects QEMU
  `xiangshan-kunminghu` (boot at `0x80000000` via `-bios`, ACLINT `0x38000000` with
  mtimecmp `+0x4000` / mtime `+0xBFF8` / MSIP `+0` at 1 MHz, serial `0x310b0000` stride 4,
  no PLIC). `.ShaktiC` selects QEMU `shakti_c` (RV64, 128 MiB RAM at `0x80000000` via
  `-kernel`, ACLINT `0x02000000` at 10 MHz, PLIC `0x0c000000`, Shakti UART
  `0x00011300`; QEMU marks the machine deprecated and unmaintained, and its UART
  has no wired PLIC interrupt source). `.MicrochipIcicle`, `.Spike`, `.K230`,
  `.MilkvDuo`, `.RiscvServerRef`, `.TtAtlantis`, `.XiangshanKunminghu` and
  `.ShaktiC` on RV32, and `.SifiveE`/`.Opentitan` on RV64, fail closed. QEMU's
  `microchip-icicle-kit` starts all harts at the kernel entry; `_start` parks
  hart 1 while hart 0 (the E51 management core, RV64IMAC) runs the program, so use
  `riscv64imac`. Its MMUART0 at `0x20000000` is a 16550 with 4-byte register stride (LSR
  at `+0x14`, IER at `+0x4`) on PLIC source 90. QEMU `spike` has CLINT at `0x02000000` but
  no PLIC or MMIO UART; console and exit use the HTIF device. The RISC-V ELF emits weak
  8-byte `tohost`/`fromhost` globals in a `.tohost` section for QEMU's HTIF symbol lookup;
  `apps/QemuSpikeProbe/spike.ld` places that section at `0x80080000`.
- Context frames are 256 bytes, or 528 bytes with `f0`-`f31`/`fcsr`; `mstatus` is restored with
  `MPP=M`, `MPIE=1`, and `FS`/`VS=Initial` so tasks may use the FPU and vector unit.
- A vector task's `v0`-`v31` are saved below the GPR frame in a `vlenb`-sized area together with
  `vtype`, `vl`, and `vcsr`, and restored before the GPRs, so preemptive switches preserve any
  vector register length at run time.
- The 16384-byte port block reserves slots for harts 0 and 1 (PureBloodedRTOS uses 2 cores):
  roots at 0, 64-byte context slots at 1024, 4-byte/hart current/deferred/ISR words at
  8192/8224/8256, 16-byte/hart tick slots at 8288 (handler, period), 16-byte/hart cross-core
  slots at 8416 (handler, flag), 3072-byte/hart IRQ slots at 8544 (192 sources x 16 bytes:
  handler, flag, priority; covers PolarFire PLIC source 90), and the machine word at the final
  4 bytes offset 16380. Harts read `mhartid`; `_start` parks secondary harts in `wfi` until
  `std.target.start_core1(entry)` (once only) sets the shared entry and writes hart 1's CLINT
  MSIP, then runs the entry on a private 16 KiB stack.
- Each hart has its own CLINT `mtimecmp` at `0x02004000 + 8*hart` (10 MHz timebase); timer
  interrupts re-arm the next tick and call that hart's handler at `mcause` 7. Cross-core yields
  write CLINT MSIP at `0x02000000 + 4*hart` and dispatch the registered handler at `mcause` 3.
  External interrupts use the QEMU `virt` PLIC per hart: M-mode context `2*hart`, priority at
  `0x0c000000`, enable at `0x0c002000 + 0x80*context`, threshold/claim at
  `0x0c200000 + 0x1000*context` (+0 threshold, +4 claim/complete); `irq_enable` also sets
  `mie.MEIE`.

## C ABI

`lp64`/`lp64d` aggregate classification matches Clang: 1-byte, 2-byte, 3-4-byte, and 5-8-byte
records coerce to `i8`/`i16`/`i32`/`i64`; 9-16-byte records coerce to `[2 x i64]`; larger records
pass indirectly. Under `lp64d`, non-union structs with one or two scalar fields (float, double,
or integer/pointer up to 64 bits) pass in `fa`/`a` registers; variadic calls and all other
records use the integer rules.

QEMU machine timer helpers `std.port.qemu_time_hz()` and `std.port.qemu_time_now()` expose the selected machine timebase and current mtime/ibex-timer count for `runtime.Time` layers (ESP32-C6 continues to use its SYSTIMER layer).
