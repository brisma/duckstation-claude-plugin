---
description: "DuckStation GPU, SPU, and hardware inspection tools: VRAM access, GPU state, texture debugging, VRAM watchpoints, SPU voices/reverb, DMA channels, timers, interrupts, GTE registers, MDEC state. Use when debugging graphics, audio, or hardware state on PS1."
---

# DuckStation GPU, SPU & Hardware Tools

## GPU State

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_gpu_state(aspect?)` | aspect: registers\|draw\|stats\|crtc\|all | Read GPU state by aspect |

**Aspects:**
- `registers` (default) -- GPUSTAT, display resolution, interlace mode, PAL/NTSC, resolution scale
- `draw` -- texture page, semi-transparency mode, dithering, draw area, mask bit settings
- `stats` -- rendered resolution, refresh frequencies, aspect ratio, internal scale
- `crtc` -- beam position, horizontal/vertical timing, display rects, scanline counts
- `all` -- everything above combined

## VRAM Access (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `dump_vram(path?, format?)` | format: png\|bin | Dump full 1024x512 VRAM to file. Path auto-generated if omitted. |
| `read_vram_region(x, y, width, height, format?)` | format: png\|raw | Read rectangular VRAM region |
| `write_vram_region(x, y, width, height, input_path, format?)` | format: raw | Write raw pixel data into VRAM region |

**VRAM layout:** The PS1 VRAM is 1024x512 pixels, 16-bit per pixel (5:5:5:1 RGB). It holds framebuffers, textures, CLUTs, and sprite data -- all interleaved. Use `dump_vram` as PNG for visual inspection, or `bin` for raw 16-bit pixel data.

**Coordinates:** x and y are in VRAM pixel coordinates. The framebuffer is typically at (0,0) and (0,240) for double-buffering, with textures elsewhere.

## VRAM Watchpoints

| Tool | Parameters | Description |
|------|-----------|-------------|
| `vram_watch(action, ...)` | action: add\|remove\|list\|last_hit | Manage VRAM write watchpoints |

**Action-specific parameters:**
- `add` -- `x`, `y`, `width`, `height` (VRAM coordinates)
- `remove` -- `id` (watchpoint ID)
- `list` -- (no extra params)
- `last_hit` -- returns PC, VRAM coordinates, full GPR snapshot, and stack context

**Usage:** VRAM watchpoints are the primary way to find which code renders a specific UI element or sprite. Set a watch on the pixel region of interest, then play until it triggers. The returned PC points to the GPU command submission code, and the full GPR snapshot helps trace back through the call chain.

## GPU Recording

| Tool | Parameters | Description |
|------|-----------|-------------|
| `gpu_dump(action, path?, num_frames?)` | action: start\|stop, num_frames=1 | Control GPU command dump recording |
| `take_screenshot(path?)` | -- | Capture current display output to file. Always returns `{path}` (auto-generated if omitted). |

## SPU

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_spu_state(detail?, voice?)` | detail: basic\|voices\|reverb, voice: 0-23 | Read SPU state at various detail levels |
| `dump_spu_ram(path?)` | optional file path | Dump all 512 KB of SPU RAM to file. Path auto-generated if omitted. |

**Detail levels:**
- `basic` (default) -- control/status registers, main volume, CD volume levels
- `voices` -- per-voice state: volume, pitch, ADSR envelope, current address (all 24 voices, or specify `voice` for a single one)
- `reverb` -- reverb configuration: 32 registers, work area address, input/output volumes

**SPU notes:** The PS1 has 24 hardware voices and 512 KB of dedicated sound RAM. Voices play ADPCM samples from SPU RAM.

## Hardware State

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_hardware_state(subsystem)` | subsystem: dma\|timers\|interrupts\|mdec\|timing_events | Read hardware subsystem state |

**Subsystems:**
- `dma` -- all 7 DMA channels with control registers, DPCR, DICR
- `timers` -- 3 hardware timers: counter value, target, clock source, mode
- `interrupts` -- IRQ status register, mask register, active interrupt flags
- `mdec` -- MDEC decoder status: active, decoding flag, FIFO state, current block
- `timing_events` -- all active timing events: GPU, SPU, CDROM, timer scheduled callbacks

**DMA channels:** 0=MDEC in, 1=MDEC out, 2=GPU, 3=CD-ROM, 4=SPU, 5=PIO, 6=OTC (ordering table clear).

## GTE (2 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_gte_registers()` | -- | All 64 GTE registers (32 data + 32 control) |
| `set_gte_register(index, value)` | index: 0-63 | Write a single GTE register |

**GTE:** The Geometry Transformation Engine is the PS1's vector coprocessor. Registers 0-31 are data (vectors, matrices, colors), 32-63 are control (rotation matrix, translation vector, projection settings). Use for 3D coordinate debugging.

## Other (2 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_memory_map()` | -- | PS1 memory region layout with base addresses and sizes |
| `get_pgxp_state()` | -- | PGXP sub-pixel precision tracking state (enhanced rendering feature) |
