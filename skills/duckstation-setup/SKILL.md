---
description: "DuckStation MCP server setup: enabling the MCP server, HTTP transport configuration, connection troubleshooting. Use when setting up or troubleshooting DuckStation MCP connection."
---

# DuckStation MCP Server Setup

## Overview

DuckStation has a **built-in MCP server** — no external process or sidecar is needed. The emulator itself serves the MCP protocol over HTTP.

## Enabling the MCP Server

### Via GUI
1. Open DuckStation
2. Go to **Debug menu** (may need to enable advanced settings first)
3. Set **EnableMCPServer = true**

### Via settings.ini
Add or modify these entries in `settings.ini`:

```ini
[Debug]
EnableMCPServer = true
MCPServerPort = 2346
```

The default port is **2346**.

## Transport

- **Protocol:** Streamable HTTP (JSON-RPC 2.0)
- **Endpoint:** `http://localhost:2346/mcp`
- **Max HTTP body:** 4 MB
- **Max SSE clients:** 4

The server starts automatically when DuckStation launches (if enabled). It does not require a game to be running — `get_status` works even with no game loaded and returns `state: "shutdown"`.

## Thread Safety

All MCP tool handlers run on the **core emulator thread**. This is single-threaded by design — tool calls are serialized and never race with each other or the emulation loop.

## Troubleshooting

1. **Server not responding:** Verify `EnableMCPServer = true` in settings. The setting must be enabled before launching DuckStation (or restart after changing).
2. **Port conflict:** Check that port 2346 is not in use by another process. Change `MCPServerPort` if needed.
3. **Connection refused:** The server only binds to localhost. Remote connections are not supported.
4. **Tools returning errors about no system:** Most tools require a game to be running. Use `boot_game()` first, or `get_status()` to check current state.
5. **Timeout on tool calls:** Some operations (like `dump_ram`) may take longer. The emulator pauses during tool execution to ensure consistent state.
