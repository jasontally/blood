# Bare-metal 64-bit RISC-V (`riscv64imac`, `riscv64imafdc`, `riscv64imafdcv`)

This program self-tests the QEMU `virt` runtime with no C shim: NS16550 UART output and the
SiFive test finisher are driven with `std.hw` MMIO helpers, then heap/`Vec`, `u64` division, `f32`/`f64`
arithmetic, 64-bit atomics, and `simd<i32, 4>` are checked. On `riscv64imafdcv` the vector
instructions use RVV 1.0.

```sh
brew install llvm lld qemu
(cd examples/riscv64 && blood build --target riscv64imafdc . -o /tmp/rv64.elf)
qemu-system-riscv64 -M virt -bios none -nographic -kernel /tmp/rv64.elf -cpu rv64

(cd examples/riscv64 && blood build --target riscv64imafdcv . -o /tmp/rv64v.elf)
qemu-system-riscv64 -M virt -bios none -nographic -kernel /tmp/rv64v.elf -cpu rv64,v=true,vlen=256
```

Expect `rv64vec: start` then `PASS rv64vec` and QEMU exit 0. See [`docs/riscv64.md`](../../docs/riscv64.md)
for the runtime, linker-symbol, port, and ABI contract.
