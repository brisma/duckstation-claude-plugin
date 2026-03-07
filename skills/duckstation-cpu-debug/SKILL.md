---
description: "DuckStation CPU debugging and memory tools: registers, disassembly, breakpoints, stepping, memory read/write/search/scan, RAM dumps, executable injection. Use when debugging PS1 code, setting breakpoints, or inspecting memory."
---

# DuckStation CPU Debugging & Memory Tools

## Execution Control (7 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `pause()` | -- | Pause the running system |
| `continue()` | -- | Resume execution (async -- poll `wait_for_pause`) |
| `step_into()` | -- | Execute single instruction, returns register state |
| `step_over()` | -- | Step over: async, poll `wait_for_pause` to detect stop |
| `step_out(max_instructions?)` | max_instructions=10000 | Run until current function returns (async) |
| `frame_step()` | -- | Advance exactly one frame then pause |
| `wait_for_pause()` | -- | Poll: returns `{status: 'paused', pc}` or `{status: 'running'}` |

**Notes:**
- `step_into` is synchronous (returns immediately with register state). `step_over`, `step_out`, and `continue` are asynchronous -- they resume execution and return immediately. Use `wait_for_pause` to poll until the system stops.
- `frame_step` advances one frame. Call repeatedly for multiple frames.

## Registers (2 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `read_registers(group?)` | group: all\|gpr\|cop0\|gte | Read CPU registers by group |
| `write_register(name, value)` | name: "v0", "sp", "pc", "COP0_SR", etc. | Write a single register |

**Register names:** zero, at, v0-v1, a0-a3, t0-t9, s0-s7, k0-k1, gp, sp, fp, ra, hi, lo, pc. COP0 registers are prefixed with `COP0_` (e.g. `COP0_SR`, `COP0_CAUSE`, `COP0_EPC`). To set the program counter, use `write_register(name="pc", value=0x80XXXXXX)`.

## Disassembly & Tracing

| Tool | Parameters | Description |
|------|-----------|-------------|
| `disassemble(address, count?)` | count=20 | Disassemble N instructions starting at address |
| `trace(action)` | action: start\|stop\|status | Control CPU instruction trace logging (**WARNING:** massive output) |

**Tips:**
- Use `disassemble` with the PC from `read_registers()` to see code around the current instruction.
- Tracing generates enormous data -- only enable for short sequences (a few hundred instructions).

## Breakpoints

| Tool | Parameters | Description |
|------|-----------|-------------|
| `breakpoint(action, type?, address?)` | action: add\|remove\|list\|enable\|disable\|clear | Manage breakpoints and watchpoints |

**Actions:**
- `add` -- create breakpoint/watchpoint (requires `type` and `address`)
- `remove` -- delete a specific breakpoint (requires `type` and `address`)
- `list` -- show all active breakpoints with hit counts
- `enable` / `disable` -- toggle without removing (requires `address`, `type` defaults to execute)
- `clear` -- remove all breakpoints at once

**Breakpoint types:**
- `execute` -- triggers when the CPU fetches the instruction at address (standard breakpoint)
- `read` -- triggers when the CPU reads from the address (data read watchpoint)
- `write` -- triggers when the CPU writes to the address (data write watchpoint)

When a breakpoint hits, execution pauses automatically. Use `read_registers()` to inspect state, then `continue()` or `step_into()` to proceed.

## CPU State (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_cop0_state()` | -- | COP0 registers with decoded bitfields (Status, CAUSE, EPC, DCIC) |
| `get_cpu_execution_state()` | -- | Pipeline state, branch delay slot, load delays, cache control |
| `get_cpu_icache_state(address?)` | optional address | Instruction cache internals (line tags, valid bits) |

## Memory Access (4 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `read_memory(address, size, format?, path?)` | format: hex\|base64 | Read bytes from memory (max 2 MB). If `path` given, writes raw bytes to file instead of returning inline. |
| `write_memory(address, data?, format?, path?)` | format: hex\|base64 | Write bytes to memory (max 2 MB). Provide `data` (inline) or `path` (read from file). |
| `dump_ram(path?)` | optional file path | Dump entire 2 MB main RAM to file. Path auto-generated if omitted. |
| `search_memory(pattern, mask?, start?)` | start=0 | Search byte pattern in RAM with optional wildcard mask |

**Address convention:** Use kuseg addresses (0x000xxxxx) or kseg0 (0x800xxxxx) -- both work. The PS1 has 2 MB RAM mirrored at 0x00000000, 0x80000000, and 0xA0000000.

**Search with wildcards:** Use `mask` to ignore certain bytes. For example, to find `00 XX 00 03` where XX is any value: pattern=`00000003`, mask=`FF00FFFF`.

## Memory Utilities (4 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `find_free_ram(start?, end?, min_size?)` | start=0x80010000, min_size=256 | Find contiguous zero-filled regions in RAM |
| `inject_executable(path, set_pc?)` | set_pc=true | Load a PS-EXE file into RAM at its load address |
| `snapshot_memory(address?, size?)` | address=0x80000000 | Take a RAM snapshot for later comparison |
| `diff_memory()` | -- | Compare current RAM with last snapshot (up to 500 changed bytes) |

**Tips:**
- `find_free_ram` is useful for locating safe regions to inject custom code or data.
- `inject_executable` loads the .text segment and optionally sets PC -- useful for testing patches without rebuilding a disc.
- `snapshot_memory` + `diff_memory` is the fast way to see what a game action changed in RAM.

## Memory Scan / Cheat Search

| Tool | Parameters | Description |
|------|-----------|-------------|
| `memory_scan(action, ...)` | action: start\|refine\|results\|reset | Iterative memory scanner (cheat search) |

**Action-specific parameters:**
- `start` -- `operator`, `value`, `size` (byte\|halfword\|word), `signed` (false), `start`, `end`
- `refine` -- `operator`, `value`
- `results` -- `offset` (0), `count` (100)
- `reset` -- (no extra params)

**Initial scan operators:** equal, not_equal, less_than, less_equal, greater_than, greater_equal, any.

**Refine-only operators (in addition to above):** changed, decreased, increased, less_than_last, less_equal_last, greater_than_last, greater_equal_last, not_equal_last, equal_last.

**Typical flow:**
1. `memory_scan(action="start", operator="equal", value=100, size="halfword")` -- find all halfwords equal to 100
2. Change the value in-game
3. `memory_scan(action="refine", operator="equal", value=85)` -- narrow to addresses now equal to 85
4. Repeat until few candidates remain
5. `memory_scan(action="results")` -- read the matching addresses

## Memory Watches

| Tool | Parameters | Description |
|------|-----------|-------------|
| `memory_watch(action, ...)` | action: add\|remove\|list | Manage persistent memory watches |

**Action-specific parameters:**
- `add` -- `address`, `description`, `size` (byte\|halfword\|word), `signed` (false), `freeze` (false)
- `remove` -- `address`
- `list` -- (no extra params, shows all watches with current values)

**Freeze mode:** When `freeze=true`, the emulator writes the watched value back every frame, effectively locking the memory location to its current value. Useful for testing with infinite health, max items, etc.
