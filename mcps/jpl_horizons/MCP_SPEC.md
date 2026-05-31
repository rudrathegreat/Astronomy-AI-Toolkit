# Model Context Protocol Specification: JPL Horizons MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `jpl_horizons` MCP server.

## Server Metadata
- **Identifier**: jpl_horizons-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://jpl_horizons/status`: Diagnostics and uptime indicators.
  - `astronomy://jpl_horizons/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
