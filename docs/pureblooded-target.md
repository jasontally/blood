# PureBlooded ESP32-S3 target interface

![pureblooded-target — Blood compiler fork: esp32s3 + riscv32imac](assets/pureblooded-target-og.svg)

Status: interface contract for `boot`, `runtime`, `drivers`, `rtos`, and board/app
integrations on branch `pureblooded-target` of the public Blood fork
[jasontally/blood](https://github.com/jasontally/blood) (Blood v0.0.28 plus the
target/port commits on this branch). Consumers must not add C, assembly,
generated C/assembly, or FFI; compiler-emitted LLVM inline asm for target
primitives is owned by this branch.

## Build target and memory map

Use the `esp32s3` target. To build the compiler for this branch with a
bootstrap Blood compiler:

```sh
git clone https://github.com/jasontally/blood.git
cd blood
git checkout pureblooded-target
blood build --dev blood.drive.main -o /path/to/blood-dev
/path/to/blood-dev build --std-store /path/to/stdstore
```

Then use the built compiler with `BLOOD_STD_STORE=/path/to/stdstore`:

```sh
BLOOD_STD_STORE=/path/to/stdstore /path/to/blood-dev build --target esp32s3 ENTRY -o app.elf
BLOOD_STD_STORE=/path/to/stdstore /path/to/blood-dev build --target esp32s3 --emit staticlib --emit-header h.h ENTRY -o lib.a
BLOOD_STD_STORE=/path/to/stdstore /path/to/blood-dev build --target esp32s3 --emit ir ENTRY -o DIR
```

ESP32-S3 has separate instruction and data buses. The runtime maps flash pages 0..7
and enables a 32 KiB ICache whose data array occupies the low IRAM-only window
`0x40370000..0x40378000`. Executable code, literal pools, and the vector table
therefore live in IRAM at or above `0x40378000` (`0x40378000..0x403E0000`, the
D/IRAM instruction alias); `.rodata`, `.data`, `.bss`, stacks, and heaps must live
in the DRAM data alias (`0x3FC88000..0x3FCF0000`, the data-bus view of
`0x40378000..0x403E0000`). The default linker script
(`compiler/drive_core/toolchain/xtensa_ld.blood`) and `PureBloodedESP32S3/linker/internal_ram.ld`
therefore use:

```ld
MEMORY {
  IRAM (rx) : ORIGIN = 0x40378000, LENGTH = 0x68000
  DRAM (rw) : ORIGIN = 0x3FC88000, LENGTH = 0x68000
}
SECTIONS {
  .iram1.vectors : ALIGN(1024) { KEEP(*(.iram1.vectors)) } > IRAM
  .text : ALIGN(4) {
    *(.literal.init) KEEP(*(.text.init))
    *(.literal .literal.*)                 /* all literals before code */
    *(.iram1 .iram1.*) *(.iram1.text .iram1.text.*)   /* runtime/handlers near vectors */
    *(.text .text.*)
  } > IRAM
  _iram_end = .;
  .dram0.dummy (NOLOAD) : {
    . = ORIGIN(DRAM) + ((_iram_end > ORIGIN(IRAM)) ? (_iram_end - ORIGIN(IRAM)) : 0);
  } > DRAM
  .rodata : ALIGN(4) { *(.srodata .srodata.*) *(.rodata .rodata.*) } > DRAM
  .data /* ... */ > DRAM
  .bss  /* ... */ > DRAM
  PROVIDE(__stack_size = 32K);
  __stack_top = ORIGIN(DRAM) + LENGTH(DRAM);   /* 0x3FCF0000 with this map */
}
```

Flash-XIP apps add `.irom.text` at `0x42000020`, keep literals and code in flash,
and place only `.iram1.vectors` and `.iram1.text` (vector table, startup, and
`@section(".iram1.text")` handlers/cache-sensitive code) in IRAM. `_start` calls
`__blood_xtensa_xip_boot` to map flash pages 0..7, enables 32 KiB 8-way
32-byte-line ICache and DCache, then calls `@main` through
`@__blood_xtensa_main_ptr`. An IRAM-only image must still start its code at or
above `0x40378000`, because enabling ICache disconnects the low 32 KiB ICache
window from the CPU instruction bus.

Board linker scripts must keep this split: `.iram1.vectors` is a 1024-byte-aligned,
KEEP'd, relocatable LOAD section in IRAM starting at the vector table; `__stack_top`
and every stack passed to `context_prepare`/`start_core1` must be data-addressable
(DRAM alias). The runtime exposes `_vector_table` only in program mode (alias
`__blood_xtensa_vector_table` always), and `_start` installs VECBASE before any call
or exception. Fixed standalone runtime reserves are sized for memory-constrained apps:
32 KiB allocator heap, 8 KiB total ISR stacks (4 KiB per core), 8 KiB core-1 bootstrap
stack, 4 KiB emulated-TLS arena, 8 KiB port block, and the linker's 32 KiB main-stack
reserve. Board/app scripts must place `.literal*` before both `.iram1.text` and `.text`
or keep `.iram1.text` within call range; the default script places `.iram1.text` right
after the literal pool near the vectors. `__blood_xtensa_vectors_install()` (also `std.port`/boot handoff code)
can install VECBASE when booting an app via a prepared start frame instead of `_start`.

## Compiler/stdlib primitives

### Section placement

```blood
@section(".iram1.text")
pub fn isr_entry() { ... }
```

`@section("name")` is allowed on top-level functions only. The name is
`[A-Za-z0-9._-]+`. The emitted function is `noinline` so its code stays in the named
section. The target keeps Xtensa literal sections before code as required by the
linker script.

### Xtensa vector table and ISR entry

The compiler emits a single `.iram1.vectors` section at offset zero:

| Offset | Vector |
|---|---|
| `0x000` | WindowOverflow4 (`s32e`/`rfwo`) |
| `0x040` | WindowUnderflow4 (`l32e`/`rfwu`) plus alloca handler in the gap |
| `0x080`/`0x0C0` | WindowOverflow8 / WindowUnderflow8 |
| `0x100`/`0x140` | WindowOverflow12 / WindowUnderflow12 |
| `0x180`/`0x1C0` | Level2 / Level3 interrupt vectors |
| `0x200`/`0x240` | Level4 / Level5 (halt) |
| `0x280`/`0x2C0` | Debug / NMI (halt) |
| `0x300` | Kernel exception (routes to exception/entry logic) |
| `0x340` | User exception / level 1 interrupt |
| `0x3C0` | Double exception (halt) |
| `0x380` | compiler literal pool (stack/dispatch/PS constants) |
| `0x400+` | ISR/syscall entry trampolines, shared restore, halt loops |

`_start` sets `PS`/stack, installs `VECBASE=_vector_table`, clears `INTENABLE` and
pending interrupts, enables CP0 (FPU), zeroes `.bss`/`.tbss`, copies `.data`/`.tdata`
when LMA differs, then calls `main`. It exits through `__blood_bare_metal_exit`.

Interrupt/syscall entry (User/Kernel vector, Level2, Level3) saves a 208-byte frame on
the interrupted task's stack (a0..a15, PS/EPS, EPC, EXCCAUSE-independent state, SAR,
LBEG/LEND/LCOUNT, SCOMPARE1, THREADPTR, CPENABLE, FPU f0..f15 + FCR/FSR), switches to
a per-core 16 KiB ISR stack (in DRAM), spills all live register windows with SP at the
interrupted SP, runs the pure-IR dispatcher, then either restores the interrupted
frame or restores a deferred-switch target frame. Handler execution runs with
`PS.INTLEVEL=3`, `EXCM=0`, `WOE=1`, `UM=1`; window overflow/underflow and level-1/3
interrupts work inside handlers. `context_request_switch_from_isr` writes the
per-core deferred slot; ISR exit saves the interrupted frame SP into the current
context slot and restores the target frame. Unsupported vectors/exceptions halt
with interrupts masked.

### `std.target` (low-level target operations)

Declared in `std/target.blood`; implemented by compiler target lowering and the
Xtensa runtime helpers. All operations trap on non-Xtensa targets.

```blood
@derive(Copy)
pub enum std.SpecialReg { Ps, Cpenable, Ccount, Ccompare0, Ccompare1, Ccompare2, Interrupt, Intenable, Threadptr, Intclear }

pub fn std.target.irq_save() -> u32
pub fn std.target.irq_restore(saved: u32)
pub fn std.target.core_id() -> u32
pub fn std.target.special_read(reg: SpecialReg) -> u32
pub fn std.target.special_write(reg: SpecialReg, value: u32)
pub fn std.target.context_switch(save_out: u32, new_sp: u32)
pub fn std.target.context_prepare(stack_top: u32, entry: u32, arg: u32, threadptr: u32) -> u32
pub fn std.target.syscall() -> ()
pub fn std.target.start_core1(entry: fn() -> ()) -> bool
pub fn std.target.halt() -> ()
```

- `irq_save` executes `rsil r, 3` (`XCHAL_EXCM_LEVEL=3`) and returns prior PS;
  `irq_restore` writes the saved PS back (`wsr.ps; rsync`).
- `core_id` reads `PRID` bit 13 (`0` = PRO, `1` = APP).
- `special_read`/`special_write` map the special registers above (`Intclear` = code 9,
  write-only; reading it traps; `.Interrupt` reads pending, writing maps to `intset`;
  `.Intenable` writes the enable mask).
- `context_prepare(stack_top, entry, arg, threadptr)` aligns `stack_top` down to 16,
  writes a 208-byte compiler-owned start frame, and returns its saved stack pointer.
  `entry` is a code address (for `fn() -> ()`, pass its code address and `arg=0` so
  the implicit env pointer in a6 is null); `arg` is the call4 first argument in a6;
  `threadptr` initializes THREADPTR. Start PS is
  `PS_UM|PS_EXCM|PS_WOE|PS_CALLINC(1)` (`0x50030`); `rfe` clears EXCM. The stack must
  be in DRAM data-addressable memory.
- `context_switch(save_out, new_sp)` is a low-level frame restore/handoff primitive
  (used by boot to enter a prepared start frame). It does not save the caller; task
  switching belongs to `std.port.context_switch`.
- `syscall()` raises Xtensa `syscall` (EXCCAUSE=1); `std.port.context_switch` uses it
  to enter the exception dispatcher for a synchronous switch.
- `start_core1(entry)` releases APPCPU via `SYSTEM_CORE_1_CONTROL_0/1` and runs
  `entry` on a runtime-provided 8 KiB DRAM stack with VECBASE/CPENABLE/interrupts
  initialized. Must be called from core 0; returns false if already started or on
  core 1. `entry` must not return (start the scheduler, then switch contexts).
- `halt` executes `waiti 0` in a loop.

## `std.port` contract (consumer-facing)

Declared in `std/port.blood`; target-lived state is in an 8 KiB internal-SRAM port
block plus runtime DRAM stacks.

### Critical sections, core, fences, halt

```blood
pub fn std.port.interrupt_save() -> u32
pub fn std.port.interrupt_restore(state: u32)
pub fn std.port.core_id() -> u32
pub fn std.port.in_isr() -> bool
pub fn std.port.fence()
pub fn std.port.cycle_count() -> u32
pub fn std.port.halt() -> ()
pub fn std.port.start_core1(entry: fn() -> ()) -> bool
```

`in_isr` reads a per-core ISR flag set by the dispatcher while an IRQ handler runs
(false in tasks and in syscall context switches). `fence` is
`std.sync.fence(.SeqCst)`; `cycle_count` reads CCOUNT. `start_core1` must be called
from core 0; `entry` must not return.

### Contexts

```blood
@derive(Eq, Hash, Copy)
pub struct std.port.ContextId { priv raw: u32 }   // 0 = none/invalid

pub fn std.port.context_create(entry: fn(u32) -> (), arg: u32, stack_size_bytes: u32) -> ContextId
pub fn std.port.context_switch(to: ContextId)
pub fn std.port.context_destroy(id: ContextId)
pub fn std.port.context_request_switch_from_isr(to: ContextId)
pub fn std.port.context_current() -> ContextId
```

- `context_create` allocates a 16-byte aligned internal-RAM (heap, DRAM data alias)
  stack (minimum 1024 bytes, rounded up to 16) and a 32-byte slot/208-byte start frame
  via `context_prepare` + the compiler task trampoline; task entry receives `arg` in
  call4 a6 and a returning task halts. Bootstrap contexts are raw 1 (core 0) and raw 2
  (core 1); user contexts start at 3 with a generation tag in the upper bits; stale
  handles trap. `ContextId.raw == 0` is the absent sentinel.
- `context_switch(to)` masks interrupts, records `to` in the per-core switch slot, and
  executes `syscall`. The exception entry saves the complete current frame on the
  current task stack and stores its SP in the current context slot; the dispatcher
  restores `to`'s frame. The switch resumes at the instruction after `syscall` when
  the task is scheduled again. It traps if called in ISR context.
- `context_destroy(id)` releases a finished context's stack/table slot; traps if it is
  the running context, bootstrap, or unknown/stale.
- `context_request_switch_from_isr(to)` records a deferred switch for the current
  core. At ISR exit the dispatcher saves the interrupted task's frame SP, updates the
  current context slot, clears the deferred slot, and restores the target context.
  From task context it switches immediately.
- All Xtensa windowed state, a0..a15, PS, EPC, SAR, loop registers, SCOMPARE1,
  THREADPTR, CPENABLE, and FPU f0..f15/FCR/FSR are saved/restored by the target
  frames; handlers run with the interrupted FPU/TLS state preserved.

### Pinned root state

```blood
@derive(Eq, Hash, Copy)
pub struct std.port.RootId { priv raw: u32 }   // 0 = invalid; slots start at 1

pub fn std.port.set_root<T>(move value: T) -> RootId
pub fn std.port.find_root<T>() -> Option<RootId>
pub fn std.port.with_root<T, R: ?Discard>(id: RootId, f: |mut T| -> R from {}) -> R
```

`set_root` allocates a stable 16-byte-aligned cell for `value` from the internal-RAM
heap, stores its type tag, and returns a handle. Up to 32 independent roots may be
pinned in one image; allocation failure traps. `find_root<T>` returns the first
initialized slot whose type tags match `T`. `with_root` checks the slot tag and lends
`mut T` to task/ISR code without FFI. Callers use critical sections or spinlocks for
cross-task/ISR access.

### Interrupt registration, tick, cross-core yield

```blood
pub fn std.port.irq_register(source: u32, priority: u32, handler: fn(u32) -> ()) -> bool
pub fn std.port.irq_unregister(source: u32)
pub fn std.port.irq_enable(source: u32)
pub fn std.port.irq_disable(source: u32)
pub fn std.port.irq_clear_pending(source: u32)

pub fn std.port.tick_timer_start(core: u32, hz: u32, handler: fn() -> ()) -> bool
pub fn std.port.tick_timer_stop(core: u32)
pub fn std.port.send_crosscore_yield(core: u32) -> bool
pub fn std.port.register_crosscore_handler(handler: fn() -> ())
```

- `irq_register` records an entry in the per-core CPU-interrupt table (sources 0..31,
  handler `fn(u32)->()` invoked as `handler(source)`) and returns true. Priority is
  recorded but hardware priority is fixed by the Xtensa interrupt number's level.
  `irq_enable`/`irq_disable` update INTENABLE; `irq_clear_pending` writes INTCLEAR.
  Peripheral routing belongs to `soc.interrupt` (`esp32s3.irq_route`).
- Supported dispatch: CPU interrupts at levels 1..3 via UserExceptionVector
  (level 1, EXCCAUSE=4), Level2 vector, and Level3 vector. Level4/5, debug, NMI, and
  double exceptions are halt-only. On each active bit the dispatcher calls the
  registered handler once; unhandled active bits are masked off in INTENABLE to avoid
  a storm.
- `tick_timer_start(core, hz, handler)` programs the local core's CCOUNT comparator:
  core 0 uses CCOMPARE0/CPU IRQ 6/level 1; core 1 uses CCOMPARE1/CPU IRQ 15/level 3. It
  returns false unless `core == core_id()`, `hz > 0`, and the 240 MHz-derived period
  fits `u32`. It enables the IRQ, sets CCOMPARE = CCOUNT + period, and the dispatcher
  re-arms CCOMPARE by adding the period before calling the captureless nullary handler
  on each tick (late ticks fire one per interrupt; `cycle_count()` is available for
  port catch-up). `tick_timer_stop(core)` clears the slot and masks that core's tick
  bit. The handler runs on the per-core ISR stack with `in_isr() == true`.
- `register_crosscore_handler(handler)` stores the current core's nullary handler,
  routes FROM_CPU source 79 (core 0) or 80 (core 1) to CPU interrupt 0 in that core's
  interrupt matrix, clears the software trigger, and enables IRQ 0.
  `send_crosscore_yield(core)` returns true only for a valid core with a registered
  handler, writes `SYSTEM_CPU_INTR_FROM_CPU_{core}` = 1, and fences. The receiver's
  dispatcher clears the trigger register and calls the registered handler.
- Handler functions should be `@section(".iram1.text")` for flash-safe IRAM execution.

## Verification and status

Implemented on branch `pureblooded-target` (checked with a compiler built from
this branch and its sealed std store):

- `@section` function attribute through parser/resolve/codec/CFG/BIR/LLVM emission.
- Intel intrinsic rows: target ops (`irq_save/restore`, core id, special regs,
  context prepare/switch, syscall, start_core1, halt, fn addr, port root addr, task
  trampoline addr, root slice); 186-row parity test covers the registry.
- Xtensa runtime: compiler-emitted `.iram1.vectors` table + alloca, window
  overflow/underflow, user/kernel/level2/level3 entry trampolines, per-core ISR
  stacks, full context restore, pure-IR interrupt/deferred-switch dispatcher, pure-IR
  64-bit divide/mod helpers, pure-IR single-precision soft-float/compiler-rt helpers
  (`__divsf3`, `__floatundisf`, `__fixunssfdi`, `sqrtf`/`__ieee754_sqrtf`, minimal
  `__errno`), 208-byte context frames, core1 boot trampoline/start.
- `std.port`: critical sections, multi-slot roots, generation-tagged contexts with
  syscall switching and deferred ISR switches, IRQ table/handlers, CCOMPARE tick
  (IRQ 6/15), crosscore FROM_CPU 79/80 -> IRQ 0, `start_core1`.

On-device verification (ESP32-S3, standalone image flashed at 0x0 with a split IRAM/DRAM
linker script, USB-Serial-JTAG console, MWDT disabled; logs under
`/private/var/folders/vc/fqdr_ztd7h7g6l5tl1sdzh5m0000gn/T/opencode/target-hwprobe/`):
- `_start` + VECBASE installation + `.rodata` strings + recursion depth 30
  (window overflow/underflow vectors) print `TARGET VEC PROBE START`, `STRLIT_OK`,
  `RECSUM=465`, then `TARGET ALIVE` continuously (`capture_full.bin`).
- Syscall context switch bootstrap <-> user task (create/switch/resume/destroy) prints
  `SWITCH BACK MAIN PASS`, `SWITCH RESUME PASS`; CCOMPARE0 IRQ 6 tick ISR dispatch
  prints `TICK ISR PASS`; root access from ISR and deferred tick switch to another task
  print `DEFERRED PASS` (`capture_isr.bin`).
- `std.port.start_core1` releases core 1; core1 CCOMPARE1 IRQ15 tick ISR and
  core0->core1 crosscore FROM_CPU80 -> IRQ0 yield print `CORE1_READY PASS`, `TICK1 PASS`,
  `SEND1 PASS`, `IPI1 PASS` (`capture_core1.bin`).
- RTOS probe4/probe5 on the same compiler/store passed tick/delay wake, queue timeout,
  blocked notify/timer callbacks, and self-IPI FROM_CPU79 -> IRQ0.

Known limits and notes:
- Standalone images are raw ROM-loaded images at 0x0; app-partition boot via a
  second-stage bootloader/board layout is owned by `boot`/`esp32s3`/`bsp`. Default
  script reserves `__stack_top = 0x3FCDB700` (DRAM data alias); `boot`'s default app
  stack top must be updated to the same data-addressable address.
- `tick_timer_start` assumes a 240 MHz CCOUNT reference; catch-up is one tick per
  interrupt.
- Handlers at Level4/5, NMI, debug, double exceptions, and unknown user/kernel
  exceptions halt with `INTENABLE=0`; no exception recovery is provided.
- FPU state is enabled and saved/restored unconditionally in target frames; CPENABLE
  must keep CP0 enabled as `_start` configures (no lazy coprocessor ownership).
- `std.target.context_switch` restores prepared frames only; use
  `std.port.context_switch` for resumable task switching.
- Single-precision `sqrtf`/division and u64<->f32 conversions use pure-IR helpers
  (host bit-exact checked and Xtensa IR object compile checked); double-precision or
  other libgcc builtins not listed above may still need helpers if used.
- Fixed stack reserves after the memory-fit pass: 4 KiB per-core ISR stack, 8 KiB
  core-1 bootstrap stack, 32 KiB allocator heap, 4 KiB emulated-TLS arena; peak stack
  use has not been instrumented (the on-device probes fit, and handler stacks are
  unmetered in the absence of a guard page). Emulated-TLS overflow traps via
  `llvm.trap` rather than wrapping.
- `--linker-script PATH` is honored for bare-metal executable links (missing paths fail
  in the linker; custom scripts receive `-Wl,-T,PATH`).
- Review record: `docs/reviews/arch-review-1.md` (initial primitives) and
  `docs/reviews/arch-review-2.md` (vector/ISR/core1 layer).

## Stack layers

![PureBlooded stack layers](assets/pureblooded-stack.svg)

Applications are at the top and silicon is at the bottom. Arrows point to dependencies; peers share a row.

```text
L6 APPLICATIONS
  blood-esp32-demo (ESP32-S3, RTOS)   PureBloodedDeviceVerify (ESP32-C6, no kernel)   PureBloodedAdaptiveDemo (ESP32-C6, no kernel)

L5 BOARD SUPPORT + KERNEL (peers; BSP and RTOS do not depend on each other)
  PureBloodedBSP: bsp -> Platform drivers; components tca9554/cst816/st77916/es8311;
                  boards waveshare_esp32s3_touch_lcd_1_85c + waveshare_esp32c6_touch_amoled_1_8
  PureBloodedRTOS: kernel + host sim, ESP32-S3 and ESP32-C6 ports (both verified);
                   no Platform package deps; used by ESP32-S3 apps only

L4 PLATFORM DRIVERS + LIVE INTEGRATION LAYERS
  drivers (depends on soc + runtime)
  PureBloodedESP32S3 live layers (depends on soc + runtime + boot)
  PureBloodedESP32C6 live layers (depends on soc + runtime + boot + drivers)

L3 PLATFORM CORE
  runtime (depends on soc)                  boot (depends on soc)

L2 PLATFORM ROOT
  soc (no package dependencies)

L1 SILICON
  ESP32-S3 (dual-core Xtensa LX7, round 360x360 LCD)   ESP32-C6 (single-core RISC-V RV32IMAC, 368x448 AMOLED)

BUILD FOUNDATION
  Blood compiler fork: pureblooded-target (esp32s3) · riscv-port (riscv32imac/riscv32imafc)
  std.hw · std.target · std.port · @section
```

- `pureblooded-target` adds the `esp32s3` target. `riscv-port` adds `riscv32imac` and `riscv32imafc` for ESP32-C6.
- Applications depend on their board package, matching live layers, and Platform packages. Only `blood-esp32-demo` depends on PureBloodedRTOS today; `PureBloodedDeviceVerify` and `PureBloodedAdaptiveDemo` do not.
- PureBloodedPlatform does not depend on PureBloodedRTOS. `soc` is the root. `runtime` and `boot` depend on `soc`; `drivers` adds `runtime`; live layers add `boot` (and `drivers` on C6).
- `bsp` depends only on Platform `drivers`. The C6 board package composes the `esp32c6` live layer directly.
