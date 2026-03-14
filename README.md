# DuckStation Claude Code Plugin

Claude Code plugin for [DuckStation](https://github.com/sadnescity/duckstation) PS1 emulator MCP integration.

Provides MCP server configuration and reference skills for DuckStation's built-in MCP server, enabling runtime debugging, memory inspection, GPU/SPU state analysis, breakpoints, VRAM watchpoints, controller automation, and more -- 148 MCP tools for PS1 reverse engineering and testing.

## Installation

Install from the Claude Code plugin marketplace:

```
/plugin marketplace add sadnescity/claude-plugins
/plugin install duckstation@sadnescity-plugins
```

## Prerequisites

- [DuckStation](https://github.com/sadnescity/duckstation) with MCP server support
- MCP server enabled in DuckStation settings:
  - Debug menu: `EnableMCPServer = true`
  - Or in `settings.ini`: `[Debug] EnableMCPServer = true`
- Default port: 2346 (configurable via `MCPServerPort`)

## What's Included

### MCP Server Configuration (`.mcp.json`)

Connects Claude Code to DuckStation's built-in MCP server via Streamable HTTP on `localhost:2346`.

### Skills

| Skill | Description |
|-------|-------------|
| `duckstation-setup` | MCP server setup, configuration, and troubleshooting |
| `duckstation-cpu-debug` | CPU debugging: registers, disassembly, breakpoints, stepping, memory read/write/search/scan, RAM dumps, executable injection |
| `duckstation-gpu-spu-hw` | GPU, SPU, and hardware: VRAM access, GPU state, VRAM watchpoints, SPU voices/reverb, DMA, timers, interrupts, GTE, MDEC |
| `duckstation-system-io` | System control, CD-ROM, controllers, save states, cheats, memory cards, game library, capture, shaders |
| `duckstation-workflows` | Reverse engineering workflows: find RAM writers, trace VRAM rendering, cheat search, RAM diff, verify ASM patches, automate UI |

## Upstream

DuckStation with MCP support: <https://github.com/sadnescity/duckstation>
