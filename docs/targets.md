# Build targets

Pass a short name or an LLVM triple to `--target` on `blood build`, `blood run` or `blood profile`.
The compiler reads every target from `TARGET_PROFILES` in
[`compiler/codegen/target_profile.blood`](../compiler/codegen/target_profile.blood).

## Supported targets

| Short name | Canonical LLVM triple | Outputs (`--emit`) | Status |
| --- | --- | --- | --- |
| `macos-arm64` | `aarch64-apple-darwin` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Tested in CI (macOS 15.0 floor); release binary |
| `macos-x64` | `x86_64-apple-darwin` | `exe`, `cdylib`, `dylib`, `ir` | Cross-compile only (15.0 floor; no `staticlib`, no CI) |
| `linux-x64` | `x86_64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Tested in CI (Ubuntu 24.04); release binary |
| `linux-arm64` | `aarch64-unknown-linux-gnu` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Release CI (cross-built, QEMU-smoked) |
| *(triple only)* | `x86_64-unknown-linux-musl` | `exe`, `staticlib`, `ir` | Cross-compile (needs `musl-dev` or `BLOOD_MUSL_SYSROOT`) |
| *(triple only)* | `aarch64-unknown-linux-musl` | `exe`, `staticlib`, `ir` | Cross-compile (needs `musl-dev` or `BLOOD_MUSL_SYSROOT`) |
| `windows-x64` | `x86_64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental; tested in CI (`windows.yml`) |
| `windows-arm64` | `aarch64-pc-windows-msvc` | `exe`, `cdylib`, `dylib`, `ir` | Experimental, cross-compile only (ABI checks only) |
| `wasm32-unknown` | `wasm32-unknown-unknown` | `exe`, `cdylib`, `ir` | Tested in CI (`ui-preview`); needs `wasm-ld` |
| `wasm32-wasi` | `wasm32-wasip1` | `exe`, `cdylib`, `ir` | Cross-compile (no syscalls linked); needs `wasm-ld` |
| `ios-arm64` | `arm64-apple-ios17.4` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `ios-sim-arm64` | `arm64-apple-ios17.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `maccatalyst-arm64` | `arm64-apple-ios17.4-macabi` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `tvos-arm64` | `arm64-apple-tvos17.4` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `tvos-sim-arm64` | `arm64-apple-tvos17.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `visionos-arm64` | `arm64-apple-xros1.1` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `visionos-sim-arm64` | `arm64-apple-xros1.1-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `watchos-arm64` | `arm64-apple-watchos26.0` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK; 26.0+ only) |
| `watchos-sim-arm64` | `arm64-apple-watchos10.4-simulator` | `staticlib`, `ir` | Cross-compile on macOS (Xcode SDK) |
| `android-arm64` | `aarch64-unknown-linux-android28` | `exe`, `cdylib`, `staticlib`, `dylib`, `ir` | Cross-compile (NDK API 28+) |
| `esp32s3` | `xtensa-esp32s3-unknown` | `exe`, `staticlib`, `ir` | Experimental bare-metal Xtensa ESP32-S3 (single-threaded, emulated TLS); needs Espressif `esp-clang`; see [`xtensa.md`](xtensa.md) |
| `riscv32imac` | `riscv32imac-unknown-none-elf` | `exe`, `staticlib`, `ir` | Bare-metal RV32IMAC (`ilp32` soft-float); needs `ld.lld`; see [`riscv32.md`](riscv32.md) |
| `riscv32imafc` | `riscv32imafc-unknown-none-elf` | `exe`, `staticlib`, `ir` | Bare-metal RV32IMAFC (`ilp32f` hard-float `f32`); needs `ld.lld`; see [`riscv32.md`](riscv32.md) |
| `riscv64imac` | `riscv64imac-unknown-none-elf` | `exe`, `staticlib`, `ir` | Bare-metal RV64IMAC (`lp64` soft-float, `medany`); QEMU `virt`; needs `ld.lld`; see [`riscv64.md`](riscv64.md) |
| `riscv64imafdc` | `riscv64imafdc-unknown-none-elf` | `exe`, `staticlib`, `ir` | Bare-metal RV64IMAFDC (`lp64d` hard-float `f32`/`f64`, `medany`); QEMU `virt`; see [`riscv64.md`](riscv64.md) |
| `riscv64imafdcv` | `riscv64imafdcv-unknown-none-elf` | `exe`, `staticlib`, `ir` | Bare-metal RV64IMAFDCV (`lp64d`, vector 1.0 + `zvl128b`, `medany`); QEMU `virt -cpu rv64,v=true`; see [`riscv64.md`](riscv64.md) |

## Other accepted spellings

- **WebAssembly aliases:** `wasm32` maps to `wasm32-unknown-unknown`; `wasi` and `wasip1` map to `wasm32-wasip1`.
- **RISC-V bare-metal aliases:** `riscv32imac-none-elf` maps to `riscv32imac-unknown-none-elf`; `riscv32imafc-none-elf` maps to `riscv32imafc-unknown-none-elf`; `riscv64imac-none-elf`, `riscv64imafdc-none-elf`, and `riscv64imafdcv-none-elf` map to their `-unknown-none-elf` triples. An ABI-less `riscv64-...` triple is refused.
- **Linux triples:** Vendor tokens from `clang -dumpmachine`, `amd64`, and `arm64` are accepted.
- **Apple triples:** Omitted or newer versions normalize to the floor (macOS 15.0 / `darwin24`); lower `macos`/`macosx`, `darwin<N>` and Apple app versions are refused. Override macOS with `MACOSX_DEPLOYMENT_TARGET` ([defaults](blood-defaults.md#macos-version)). `arm64_32`, `arm64e` and 32-bit Apple targets are unsupported.
- **Android triples:** `android` defaults to API 28; `android<N>` is accepted for `N >= 28`. Set `ANDROID_NDK_HOME`, `ANDROID_HOME` or `BLOOD_CC` to build.

## Notes

- `staticlib` works for arm64 Apple and Linux/Android ELF targets (glibc, musl, Bionic).
- Linux glibc cross-builds: if Clang lacks a sysroot, set `BLOOD_CC` to a wrapper named `clang` or `<triple>-clang` (no `.sh` suffix) passing `--target=<triple> --sysroot=<dir>` (optional `-B<gcc-dir>`).
- Linux musl isolates `c_sources` via `-nostdlibinc -isystem` (`musl-dev`, native musl, or `BLOOD_MUSL_SYSROOT`); `--emit ir` is host-free.
- Apple app targets (iOS, Mac Catalyst, tvOS, visionOS, watchOS) emit only `staticlib` and `ir`.
- `dylib` (`--emit dylib`) is a hot-reload image paired with a native `--export-rt` host built by the same Blood version.
- `riscv32imac` and `riscv32imafc` are bare-metal RISC-V targets (`TargetOsKind.None` / `ParsedEnv.Elf`); they support `exe`, `staticlib` (with `--emit-header`), and `ir`, and link executables directly through LLVM `ld.lld` (set `BLOOD_LD` if not on `PATH`). `--linker-script PATH` overrides the built-in QEMU `virt` RAM script. See [`riscv32.md`](riscv32.md).
- `riscv64imac`, `riscv64imafdc`, and `riscv64imafdcv` are bare-metal 64-bit RISC-V targets (`TargetOsKind.None` / `ParsedEnv.Elf`, `lp64`/`lp64d`, `medany` code model) with a 64-bit freestanding runtime and the same built-in QEMU `virt` linker script. The vector target enables V 1.0 plus `zvl128b`, lowers `simd<T, N>` operations to RVV, and saves `v0`-`v31`, `vtype`, `vl`, and `vcsr` across preemptive context switches. See [`riscv64.md`](riscv64.md).
- `esp32s3` is a bare-metal Xtensa target (`TargetOsKind.None` / `ParsedEnv.Elf` / `TargetRuntime.BareMetal` / `CAbi.Xtensa`) with a fixed 64 KiB static heap. It supports `exe`, `staticlib` (with `--emit-header`), and `ir`; static libraries omit standalone libc/emutls fallbacks so the host C runtime supplies them; `cdylib`, `dylib`, `host_export`, LTO, PGO, and sanitizers are refused by its capability table. `--linker-script PATH` applies to executable links, whose default script targets the ESP32-S3 internal SRAM window. It omits LLVM `"frame-pointer"` and stack-probe attributes because the Espressif Xtensa backend reserves `a7` for its frame pointer and also passes the sixth argument there; omitting it keeps six-argument C exports and aligned `i64` internal parameters intact. Compiles and links use Espressif `esp-clang` (discovered under `~/.espressif/tools/esp-clang`, or set `BLOOD_CC`), `--target=xtensa-esp-unknown-elf -mcpu=esp32s3 -femulated-tls`, and no `-fPIC`. It reuses the existing single-threaded freestanding runtime fallbacks (`PoolTasks`/`Tasks` fork inline with `width() == 1`, no OS threads); keep tasks sequential because the static heap is unsynchronized. See [`xtensa.md`](xtensa.md).
- WebAssembly objects and linking (`--emit exe`, `cdylib`; not `ir`) need Clang with `wasm32` and `wasm-ld`; on macOS, Apple CLT lacks `wasm32`, so install Homebrew LLVM/LLD (`brew install llvm lld`) or set `BLOOD_CC` and `BLOOD_WASM_LD`.
- See [`guide/ffi.md`](guide/ffi.md) for C library, Apple SDK and WebAssembly details, and [`windows-bootstrap.md`](windows-bootstrap.md) for building on Windows.
