---
description: "DuckStation GPU, SPU, and hardware inspection tools: VRAM access, GPU state, texture debugging, VRAM watchpoints, SPU voices/reverb, DMA channels, timers, interrupts, GTE registers, MDEC state. Use when debugging graphics, audio, or hardware state on PS1."
---

# DuckStation GPU, SPU & Hardware Tools

## GPU State (5 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_gpu_state()` | -- | Raw GPUSTAT register, display resolution, interlace mode, PAL/NTSC, resolution scale |
| `get_gpu_draw_state()` | -- | Texture page, semi-transparency mode, dithering, draw area, mask bit settings |
| `get_gpu_crtc_state()` | -- | CRTC video timing: beam position, display rects, scanline counts |
| `get_gpu_stats()` | -- | Display output metrics: rendered resolution, refresh rate, aspect ratio, internal scale |
| `reset_gpu_stats()` | -- | Reset accumulated frame statistics |

## VRAM Access (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `dump_vram(path, format?)` | format: png\|bin | Dump full 1024x512 VRAM to file |
| `read_vram_region(x, y, width, height, format?)` | format: png\|raw | Read rectangular VRAM region |
| `write_vram_region(x, y, width, height, input_path, format?)` | format: raw | Write raw pixel data into VRAM region |

**VRAM layout:** The PS1 VRAM is 1024x512 pixels, 16-bit per pixel (5:5:5:1 RGB). It holds framebuffers, textures, CLUTs, and sprite data -- all interleaved. Use `dump_vram` as PNG for visual inspection, or `bin` for raw 16-bit pixel data.

**Coordinates:** x and y are in VRAM pixel coordinates. The framebuffer is typically at (0,0) and (0,240) for double-buffering, with textures elsewhere.

## VRAM Watchpoints (4 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `watch_vram_write(x, y, width, height)` | -- | Pause execution when GPU writes to this VRAM region |
| `list_vram_watches()` | -- | List all active VRAM watchpoints |
| `remove_vram_watch(id)` | -- | Remove watchpoint by ID |
| `get_vram_watch_last_hit()` | -- | Get PC, coordinates, and GPR snapshot of last watchpoint hit |

**Usage:** VRAM watchpoints are the primary way to find which code renders a specific UI element or sprite. Set a watch on the pixel region of interest, then play until it triggers. The returned PC points to the GPU command submission code, and the full GPR snapshot helps trace back through the call chain.

## GPU Recording (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `start_gpu_dump(path?, num_frames?)` | num_frames=1 | Record GPU command trace to file |
| `stop_gpu_dump()` | -- | Stop GPU command recording |
| `take_screenshot(path?)` | -- | Capture current display output to file |

## SPU (4 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_spu_state()` | -- | Control/status registers, main volume, CD volume levels |
| `get_spu_voice_state(voice?)` | optional voice 0-23 | Per-voice state: volume, pitch, ADSR envelope, current address |
| `get_spu_reverb_state()` | -- | Reverb configuration: 32 registers, work area address, input/output volumes |
| `dump_spu_ram(path)` | file path | Dump all 512 KB of SPU RAM to file |

**SPU notes:** The PS1 has 24 hardware voices and 512 KB of dedicated sound RAM. Voices play ADPCM samples from SPU RAM. Use `get_spu_voice_state()` without a voice number to get all 24 at once, or specify a voice index for a single voice.

## Hardware Registers (7 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_dma_state()` | -- | All 7 DMA channels with control registers, DPCR, DICR |
| `get_timers_state()` | -- | 3 hardware timers: counter value, target, clock source, mode |
| `get_interrupt_state()` | -- | IRQ status register, mask register, active interrupt flags |
| `get_gte_registers()` | -- | All 64 GTE registers (32 data + 32 control) |
| `set_gte_register(index, value)` | index: 0-63 | Write a single GTE register |
| `get_mdec_state()` | -- | MDEC decoder status: active, decoding flag, FIFO state, current block |
| `get_memory_map()` | -- | PS1 memory region layout with base addresses and sizes |

**DMA channels:** 0=MDEC in, 1=MDEC out, 2=GPU, 3=CD-ROM, 4=SPU, 5=PIO, 6=OTC (ordering table clear).

**GTE:** The Geometry Transformation Engine is the PS1's vector coprocessor. Registers 0-31 are data (vectors, matrices, colors), 32-63 are control (rotation matrix, translation vector, projection settings). Use for 3D coordinate debugging.

## Timing & Performance (3 tools)

| Tool | Parameters | Description |
|------|-----------|-------------|
| `get_timing_events()` | -- | All active timing events: GPU, SPU, CDROM, timer scheduled callbacks |
| `get_latency_stats()` | -- | Frame time, CPU render time, GPU render time, audio buffer level |
| `get_pgxp_state()` | -- | PGXP sub-pixel precision tracking state (enhanced rendering feature) |
