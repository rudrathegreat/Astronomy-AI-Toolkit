# Model Context Protocol Specification: CASA Task Executor MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `casa` MCP server.

## Server Metadata
- **Identifier**: casa-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://casa/status`: Diagnostics and uptime indicators.
  - `astronomy://casa/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
