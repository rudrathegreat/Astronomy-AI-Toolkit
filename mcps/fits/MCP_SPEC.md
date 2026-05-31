# Model Context Protocol Specification: FITS Inspector MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `fits` MCP server.

## Server Metadata
- **Identifier**: fits-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://fits/status`: Diagnostics and uptime indicators.
  - `astronomy://fits/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
