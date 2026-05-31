# Model Context Protocol Specification: SKA Data Archive MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `ska` MCP server.

## Server Metadata
- **Identifier**: ska-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://ska/status`: Diagnostics and uptime indicators.
  - `astronomy://ska/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
