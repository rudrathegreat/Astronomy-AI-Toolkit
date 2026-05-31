# Model Context Protocol Specification: AstroPy Computation Engine MCP

This document details the architectural layout, protocols, resources, and tool interfaces exposed by the `astropy` MCP server.

## Server Metadata
- **Identifier**: astropy-mcp-server
- **Protocol Version**: 1.0.0
- **Exposed Resources**: 
  - `astronomy://astropy/status`: Diagnostics and uptime indicators.
  - `astronomy://astropy/logs`: Execution console buffers.

## Implementation Details
- Built using the standard MCP SDK.
- Implements standard JSON-RPC over Standard I/O (stdio) transport layers.
