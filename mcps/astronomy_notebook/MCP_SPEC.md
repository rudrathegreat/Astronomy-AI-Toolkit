# Model Context Protocol Specification: Astronomy Notebook Kernel MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `astronomy_notebook` MCP server.

## Server Metadata
- **Identifier**: astronomy_notebook-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://astronomy_notebook/status`: Diagnostics and uptime indicators.
  - `astronomy://astronomy_notebook/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
