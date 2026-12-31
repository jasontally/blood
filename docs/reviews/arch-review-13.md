# Architecture review 13: RISC-V task thread-pointer inheritance

Fresh Haiku 5.5 review (`opencode-go/claude-haiku-5-5/low`) of
`compiler/llvm/runtime/riscv32.blood` lines 85-110: APPROVE WITH NOTES. No
blocker/high/medium findings. Info: zeroing precedes tp store; inherited tp is
used when threadptr arg is 0, so tasks share creator's TLS area (intended).

Changes:
- `compiler/llvm/runtime/riscv32.blood`: context_prepare reads current tp via
  inline asm (`mv $0, tp`) and selects it when the threadptr arg is zero;
  stores selected tp at frame offset 4. Fixes hardware verification image
  hanging silently after screen line because std.port.context_create passes
  threadptr=0 and tasks then used TLS with tp=0.

Evidence:
- `blood-dev-new10 test --frozen compiler/llvm/riscv32_tests.blood`: 3/3.
- Rebuilt DeviceVerify image with new runtime booted all self-tests, answered
  UART H, 60s gate bytes=2298 panic=0 port_present=True.
- AdaptiveDemo image booted fit=368 off=0,40 detail=2 frames ~106-110 ms,
  panic=0. C6 tick probe TASK_A/TASK_B/TASK_W each once, panic=0.
