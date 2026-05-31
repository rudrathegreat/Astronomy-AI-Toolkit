# Model Context Protocol Specification: NRAO Archive MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `nrao` MCP server.

## Server Metadata
- **Identifier**: nrao-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://nrao/status`: Diagnostics and uptime indicators.
  - `astronomy://nrao/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
