# Tools list for NRAO Archive MCP

The following tools are exposed by this server:

## Tool: `search_radio_obs`
**Description**: Query radio telescope observation listings by target or project code.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "target": {
      "type": "string",
      "description": "Target source name"
    },
    "project_code": {
      "type": "string",
      "description": "NRAO project identifier"
    }
  },
  "required": [
    "target"
  ]
}
```

---
