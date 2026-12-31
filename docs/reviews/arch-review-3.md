# Architecture review 3 — std.port stack bounds and watermark scan

Reviewer: `opencode-go/claude-haiku-5-5#low` (fresh read-only sessions).
Scope: `std/port.blood` 160-200, 260-355; RTOS `port/esp32s3.blood` 45-55/200-300/318-367.

## Verdict: APPROVE WITH NOTES

`context_create` paints free stack below the 208-byte start frame with
`0xA5A5A5A5` (creation-time interrupt mask). Added `context_stack_bounds` and
`context_stack_unused_bytes` scanning the watermark. Reviewer confirmed bounds,
start-frame preservation, destroy ordering, and that zombie reap clears slot
only when it still owns the old context (no double free/leak). Rebuilt sealed
store with `/tmp/blood-dev build --std-store /tmp/stdstore-pureblooded` (389
source files).
