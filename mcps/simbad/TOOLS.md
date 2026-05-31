# Tools list for SIMBAD MCP

The following tools are exposed by this server:

## Tool: `query_object`
**Description**: Lookup coordinates, object type, and main identifiers by object name.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "name": {
      "type": "string",
      "description": "Object identifier (e.g. 'PSR J0437-4715' or 'Crab Nebula')"
    }
  },
  "required": [
    "name"
  ]
}
```

---
