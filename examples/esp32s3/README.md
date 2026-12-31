# Bare-metal Xtensa ESP32-S3 (`esp32s3`)

This example exercises the target's allocator/`Vec`, 32-bit integer operations, and a C-callable
`@export` boundary. It has no C dependencies, so it links standalone with Blood's built-in
ESP32-S3 linker script.

## Standalone ELF

```sh
cd examples/esp32s3
blood build --target esp32s3 -o /tmp/xt32demo.elf
```

`blood` discovers Espressif `esp-clang` under `~/.espressif/tools/esp-clang/*/esp-clang/bin/clang`
(override with `BLOOD_CC`). The result is an ELF32 Xtensa executable with entry `_start` in the
internal SRAM window. `main` returns `0` on success and `1` on failure; run it under an Xtensa
simulator/debugger or link it with a board BSP to observe the exit code.

To target a real flash/RAM map, pass your own `--linker-script board.ld`; see
[`docs/xtensa.md`](../../docs/xtensa.md) for the symbol contract.

## Static archive for ESP-IDF

```sh
cd examples/esp32s3
blood build --target esp32s3 --emit staticlib --emit-header /tmp/xt32demo.h \
  -o /tmp/libxt32demo.a
```

Link `/tmp/libxt32demo.a` from an ESP-IDF component; `xt32_add` is declared in the header. See the
[`blood-esp32-demo`](https://github.com/jasontally/blood-esp32-demo) repository for a complete
board integration (LCD, touch, audio, game) using this path.

## Limitations

Standalone builds do not bundle 64-bit division or soft-float compiler-rt builtins; ESP-IDF
supplies those. LTO, PGO, sanitizers, and dynamic libraries are refused on `esp32s3`.
