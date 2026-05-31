# Model Context Protocol Specification: Vizier Catalogue MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `vizier` MCP server.

## Server Metadata
- **Identifier**: vizier-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://vizier/status`: Diagnostics and uptime indicators.
  - `astronomy://vizier/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
