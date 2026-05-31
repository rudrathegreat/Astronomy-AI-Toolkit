# Model Context Protocol Specification: SIMBAD MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `simbad` MCP server.

## Server Metadata
- **Identifier**: simbad-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://simbad/status`: Diagnostics and uptime indicators.
  - `astronomy://simbad/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
