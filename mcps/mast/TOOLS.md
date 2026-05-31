# Tools list for MAST Archive MCP

The following tools are exposed by this server:

## Tool: `search_observations`
**Description**: Search observations by target name or coordinates.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "target": {
      "type": "string",
      "description": "Target object name"
    },
    "mission": {
      "type": "string",
      "description": "Space mission name (e.g. 'JWST', 'HST')"
    }
  },
  "required": [
    "target"
  ]
}
```

---
