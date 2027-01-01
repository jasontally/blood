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

- `PortMode` reads `2`. `irq_save`/`irq_restore` mask `mstatus.MIE`; `core_id` is 0.
- Context frames are 256 bytes, or 528 bytes with `f0`-`f31`/`fcsr`; `mstatus` is restored with
  `MPP=M`, `MPIE=1`, and `FS`/`VS=Initial` so tasks may use the FPU and vector unit.
- A vector task's `v0`-`v31` are saved below the GPR frame in a `vlenb`-sized area together with
  `vtype`, `vl`, and `vcsr`, and restored before the GPRs, so preemptive switches preserve any
  vector register length at run time.
- The 16384-byte port block keeps roots at 0, 64-byte context slots at 1024, current/deferred/ISR
  words at 8192/8200/8208, 16-byte tick slots at 8224 (handler, period), and 32-source IRQ slots
  at 8320. The tick is the CLINT machine timer (`mtimecmp` at `0x02004000`, 10 MHz timebase);
  timer interrupts re-arm the next tick and call the port handler at `mcause` 7. External
  interrupts use the QEMU `virt` PLIC at `0x0c000000` (context 0 enable at `0x0c002000`).

## C ABI

`lp64`/`lp64d` aggregate classification matches Clang: 1-byte, 2-byte, 3-4-byte, and 5-8-byte
records coerce to `i8`/`i16`/`i32`/`i64`; 9-16-byte records coerce to `[2 x i64]`; larger records
pass indirectly. Under `lp64d`, non-union structs with one or two scalar fields (float, double,
or integer/pointer up to 64 bits) pass in `fa`/`a` registers; variadic calls and all other
records use the integer rules.
