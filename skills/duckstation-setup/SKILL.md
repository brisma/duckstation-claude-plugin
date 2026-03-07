---
description: "DuckStation MCP server setup: enabling the MCP server, Streamable HTTP transport, connection troubleshooting. Use when setting up or troubleshooting DuckStation MCP connection."
---

# DuckStation MCP Server Setup

## Overview

DuckStation has a **built-in MCP server** -- no external process or sidecar is needed. The emulator itself serves the MCP protocol over Streamable HTTP (MCP Protocol Revision 2025-11-25).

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

- **Protocol:** Streamable HTTP (MCP 2025-11-25, also supports 2025-03-26)
- **Endpoint:** `POST http://localhost:2346/mcp` (JSON-RPC 2.0)
- **SSE support:** `GET /mcp` with `Accept: text/event-stream` opens a server-initiated event stream. Server sends a priming event immediately on connect.
- **Session management:** Server returns `MCP-Session-Id` header on **all** responses (not just initialize). Include it in all subsequent requests.
- **Protocol version header:** Server includes `MCP-Protocol-Version` header on all responses after initialization.
- **Session termination:** `DELETE /mcp` with `MCP-Session-Id` header terminates the session.
- **Max HTTP body:** 4 MB
- **Max SSE clients:** 4

The server starts automatically when DuckStation launches (if enabled). It does not require a game to be running -- `get_status` works even with no game loaded and returns `state: "shutdown"`.

## Thread Safety

All MCP tool handlers run on the **core emulator thread**. This is single-threaded by design -- tool calls are serialized and never race with each other or the emulation loop.

## Troubleshooting

1. **Server not responding:** Verify `EnableMCPServer = true` in settings. The setting must be enabled before launching DuckStation (or restart after changing).
2. **Port conflict:** Check that port 2346 is not in use by another process. Change `MCPServerPort` if needed.
3. **Connection refused:** The server only binds to localhost. Remote connections are not supported.
4. **Tools returning errors about no system:** Most tools require a game to be running. Use `boot_game()` first, or `get_status()` to check current state.
5. **Timeout on tool calls:** Some operations (like `dump_ram`) may take longer. The emulator pauses during tool execution to ensure consistent state.
6. **Session errors (400):** Ensure you include the `MCP-Session-Id` header from the initialize response on all subsequent requests.
