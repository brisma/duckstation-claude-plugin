---
description: "DuckStation MCP server setup: enabling the MCP server, Streamable HTTP transport, connection troubleshooting. Use when setting up or troubleshooting DuckStation MCP connection."
---

# DuckStation MCP Server Setup

## Overview

DuckStation has a **built-in MCP server** -- no external process or sidecar is needed. The emulator itself serves the MCP protocol over Streamable HTTP (MCP Protocol Revision 2026-07-28, compatible with 2025-11-25 and earlier `initialize`-based clients).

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

- **Protocol:** Streamable HTTP. MCP 2026-07-28 (stateless) plus the `initialize`-based revisions 2025-11-25, 2025-06-18 and 2025-03-26 on the same endpoint; the era is chosen per request.
- **Endpoint:** `POST http://localhost:2346/mcp` (JSON-RPC 2.0)
- **2026-07-28 requests:** no handshake and no session. Each request carries `_meta["io.modelcontextprotocol/protocolVersion"]` and `clientCapabilities`, plus the `MCP-Protocol-Version` and `Mcp-Method` headers (and `Mcp-Name` for `tools/call`, `resources/read`, `prompts/get`). A missing or mismatched header returns 400. `server/discover` lists supported versions and capabilities. `subscriptions/listen` replaces the GET stream and `resources/subscribe`: the POST response stays open as an SSE stream of `notifications/resources/updated`.
- **Legacy (`initialize`) clients:** unchanged behaviour. The server returns `MCP-Session-Id`; include it in subsequent requests. `GET /mcp` with `Accept: text/event-stream` opens the server event stream and `DELETE /mcp` ends the session. These apply only to legacy clients.
- **Errors:** an unknown tool is a JSON-RPC error (-32602), not a tool result with `isError`. An unsupported version returns 400 with the supported list. A non-local `Origin` header is rejected with 403.
- **Max HTTP body:** 4 MB
- **Max streams:** 4 per kind (legacy SSE clients, `subscriptions/listen` streams)

The server starts automatically when DuckStation launches (if enabled). It does not require a game to be running -- `get_status` works even with no game loaded and returns `state: "shutdown"`.

## Thread Safety

All MCP tool handlers run on the **core emulator thread**. This is single-threaded by design -- tool calls are serialized and never race with each other or the emulation loop.

## Troubleshooting

1. **Server not responding:** Verify `EnableMCPServer = true` in settings. The setting must be enabled before launching DuckStation (or restart after changing).
2. **Port conflict:** Check that port 2346 is not in use by another process. Change `MCPServerPort` if needed.
3. **Connection refused:** The server only binds to localhost. Remote connections are not supported.
4. **Tools returning errors about no system:** Most tools require a game to be running. Use `boot_game()` first, or `get_status()` to check current state.
5. **Timeout on tool calls:** Some operations (like `dump_ram`) may take longer. The emulator pauses during tool execution to ensure consistent state.
6. **400 errors:** legacy clients must send the `MCP-Session-Id` from the initialize response; 2026-07-28 clients must send matching `MCP-Protocol-Version` / `Mcp-Method` / `Mcp-Name` headers and the `_meta` protocol version.
