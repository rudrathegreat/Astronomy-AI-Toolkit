# Model Context Protocol Specification: MAST Archive MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `mast` MCP server.

## Server Metadata
- **Identifier**: mast-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://mast/status`: Diagnostics and uptime indicators.
  - `astronomy://mast/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
