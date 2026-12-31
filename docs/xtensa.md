# Building for bare-metal Xtensa (ESP32-S3)

Blood supports cross-compiling bare-metal Xtensa ESP32-S3 ELF executables, C-callable static
archives, and LLVM IR from macOS and Linux hosts, using a Blood compiler with the experimental
`esp32s3` target and Espressif's `esp-clang` toolchain.

## Target

| Short name | Triple | ISA / ABI | Object format | Status |
| --- | --- | --- | --- | --- |
| `esp32s3` | `xtensa-esp32s3-unknown` | Xtensa LX7 / ESP32-S3, 32-bit, `CAbi.Xtensa` | ELF | Experimental bare-metal target |

`esp32s3` is modeled as a bare-metal target, not as WebAssembly:

- `TargetOsKind.None`, `ParsedEnv.Elf`, `TargetRuntime.BareMetal`
- `TargetArch.Xtensa`, `CAbi.Xtensa`, 32-bit pointers
- fixed 64 KiB internal `.bss` heap (`@__blood_heap`), single-threaded runtime
- ELF output suffix `.elf`

`TargetProfile.llvm_triple()` maps the canonical triple to Espressif's registered backend triple
`xtensa-esp-unknown-elf`; emitted IR keeps `target triple = "xtensa-esp32s3-unknown"`.

## Host prerequisites

- **Blood:** a compiler built from the `esp32s3-target` branch (see the workspace README).
- **Espressif `esp-clang`:** provides the Xtensa LLVM backend, `llc`, `ld.lld`, and `llvm-ar`.
  Blood discovers it under `~/.espressif/tools/esp-clang/*/esp-clang/bin/clang`; set `BLOOD_CC` to
  override the path.
- **Optional for board flashing:** ESP-IDF v6.1+ with the `esp32s3` target and esptool.

## Build modes and capabilities

| Output | Command | Notes |
| --- | --- | --- |
| IR | `blood build --target esp32s3 --emit ir ENTRY -o DIR` | Keeps the canonical Xtensa triple and emits no `_start` in library IR. |
| Static archive | `blood build --target esp32s3 --emit staticlib --emit-header out.h ENTRY -o libfoo.a` | C-linkable archive; omits `_start` and libc/emutls fallbacks so the host C runtime/libgcc supplies them; emits a C11 header. |
| ELF executable | `blood build --target esp32s3 ENTRY -o app.elf` | Links a standalone ELF with the built-in linker script (or `--linker-script PATH`); includes weak `_start` startup. |

Run the commands from the package directory (or pass a package-qualified entry such as
`xt32demo.main` when that package is loaded in the workspace).

`exe`, `staticlib`, and `ir` are supported. `cdylib`, `dylib`, and `host_export` are refused with a
target capability message. `--linker-script PATH` applies to executable links only. PGO,
sanitizers, and LTO are refused on this bare-metal target. `blood run --target esp32s3` is refused
with guidance to build and flash or use a simulator.

## Runtime and linker-script contract

Standalone executables get a weak `_start` in `.text.init`, a compiler-emitted
`.iram1.vectors` table (window overflow/underflow, alloca, level2/3 interrupt and exception
vectors, ISR trampolines), and a weak `__blood_bare_metal_exit(i32)`. `_start`:

- sets `sp` to `__stack_top` (a DRAM data-addressable address) and initializes the Xtensa window
- installs `VECBASE=_vector_table`, clears `INTENABLE`/pending bits, and enables coprocessor 0
  (ESP32-S3 FPU) in `CPENABLE`
- copies `.data` and `.tdata` from LMA to VMA when they differ
- zeroes `.tbss` and `.bss`, including the 32 KiB allocator heap
- calls `main(0, null)` and passes its return code to `__blood_bare_metal_exit` (default `waiti 0`
  halt loop; board code may provide a strong override)

The default linker script (`compiler/drive_core/toolchain/xtensa_ld.blood`) uses the ESP32-S3
split memory map:

- `IRAM (rx)` at `0x40370000`, length `0x70000`: `.iram1.vectors` (1024-byte aligned, KEEP),
  all `.literal*`, `.iram1.text` (runtime/ISR helpers near the vectors), then `.text*`.
- `DRAM (rw)` at `0x3FC88000`, length `0x68000` (data-bus alias of `0x40378000..0x403E0000`):
  `.dram0.dummy` skips physical D/IRAM occupied by code, then `.rodata`, `.tdata`, `.tbss`,
  `.data`, `.bss`, and the initial stack. The first 32 KiB of IRAM (`0x40370000..0x40378000`) has
  no data alias; data accesses there trap (`EXCCAUSE=3` LoadStoreError).

It defines:

- `__stack_top` = `0x3FCF0000` (DRAM alias, 16-byte aligned; 32 KiB `__stack_size` reserved)
- `__data_load`, `__data_start`, `__data_end`
- `__tdata_load`, `__tdata_start`, `__tdata_end`
- `__tbss_start`, `__tbss_end`
- `__bss_start`, `__bss_end`
- `__blood_heap_start`, `__blood_heap_end` (informational; the allocator uses fixed `@__blood_heap`)

For a real board flash/RAM map, pass `--linker-script board.ld`.

Standalone executables get the IRAM vector/ISR runtime, `__blood_xtensa_vectors_install`,
`__blood_xtensa_start_core1`, pure-IR single-precision soft-float helpers (`__divsf3`,
`__floatundisf`, `__fixunssfdi`, `sqrtf`, `__ieee754_sqrtf`, `__errno`), byte-loop
`memcpy`/`memmove`/`memset`, weak-hidden libc/runtime primitives, `_exit` routed through `__blood_bare_metal_exit`, and a small single-threaded
`__emutls_get_address` arena for compiler-generated emulated-TLS controls. Static libraries omit
those libc/emutls fallbacks so the linking C runtime (ESP-IDF/newlib) and libgcc supply per-task
TLS, malloc, printf, and string functions with their stronger definitions. Standalone 64-bit
division/soft-float builtins are not bundled; link `libgcc`/compiler-rt if a standalone program
needs them (an ESP-IDF build supplies them).

## Espressif Clang discovery and flags

`cc_resolve_for_target` upgrades a bare default `clang` to the discovered Espressif clang for
`esp32s3`. Compiles use:

- `--target=xtensa-esp-unknown-elf`
- `-mcpu=esp32s3`
- `-femulated-tls`
- no `-fPIC` (Xtensa rejects PIC relocations in the backend)

Executable links add `-nostdlib`, `-Wl,-T,<script>`, and `-Wl,--gc-sections`. `ld.lld` discovery is
left to the Espressif clang driver (the host `lld` may not support Xtensa). The ELF `.deplibs`
scanner skips valid ELF32 objects, which cannot carry the ELF64 `.deplibs` section.

## Embedding in ESP-IDF

Build a static archive from the package that declares its `@export` C symbols, then link it from
the ESP-IDF component. The ESP32-S3 demo does this:

```sh
cd blood-esp32-demo/blood
blood build --target esp32s3 --emit staticlib blooddemo -o ../main/blood/libblooddemo.a
cd ..
idf.py set-target esp32s3
idf.py build
```

`main/CMakeLists.txt` links `blood/libblooddemo.a` into the `main` component. The C BSP keeps only
ESP-IDF transport shims, framebuffer allocation, and the FreeRTOS LCD DMA callback (`IRAM_ATTR`).

## Xtensa backend workarounds

- **`a7` frame-pointer/argument conflict:** the Espressif Xtensa backend reserves `a7` for its frame
  pointer and also passes the sixth argument there. `esp32s3` omits LLVM `"frame-pointer"` and
  stack-probe attributes so six-argument C exports and aligned `i64` parameters stay intact.
- **FP-constant selects crash Xtensa ISel:** esp-clang 21.1.3's DAGCombiner turns a select of two
  floating-point constants into an indexed constant-pool load that cannot be selected
  (`XtensaISD::PCREL_WRAPPER`). Optimized Xtensa compiles pass `-mllvm -combiner-disabled` until
  esp-clang carries the upstream fix (llvm/llvm-project#231056); remove the flag once the
  installed esp-clang release includes it.
- **Private linkage:** the backend drops `define private` functions from objects; Xtensa runtime
  helpers emitted as `private` are rewritten to `internal` before object emission.
- **Volatile width:** 64-bit volatile operations are rejected on Xtensa.
- **PIC:** Xtensa rejects PIC relocations; bare-metal objects compile without `-fPIC`.

## C ABI

`CAbi.Xtensa` is 32-bit (ILP32) with 32-bit C `long`/`size_t`. C records are classified for the
Xtensa windowed ABI: records up to 4 bytes pass as `i32`; records up to 24 bytes pass as
`[N x i32]` or, when 8-byte aligned, `[N x i64]`; larger records pass `byval`. Scalar integer,
pointer, slice, and narrow-integer extension rules match the ESP-IDF C boundary used by the demo.
Floating-point C-call arguments/returns have not been validated as a stable public ABI on this
target yet; keep cross-boundary data in integer/pointer/aggregate forms.

## Limitations

- Experimental pre-alpha target; no backward-compatibility promise.
- Single-threaded runtime and fixed 64 KiB heap; tasks fork inline (`width() == 1`).
- Standalone links use the split IRAM/DRAM default script and do not boot through the ESP32-S3 ROM
  bootloader by themselves; flash through a board image/bootloader or supply a board linker script.
  Board scripts must keep executable sections in IRAM and read-only/writable data and stacks in
  the DRAM data alias (`0x3FC88000+`), and must provide `.iram1.vectors` at a 1024-byte-aligned IRAM
  address with `KEEP(*(.iram1.vectors))`.
- LTO, PGO, sanitizers, and dynamic libraries are not supported.
- The example exits `0` on success and `1` on failure; use a debugger/simulator or add board-level
  output to observe it.
