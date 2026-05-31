# Tools list for Vizier Catalogue MCP

The following tools are exposed by this server:

## Tool: `query_catalog`
**Description**: Query tables inside a specific catalog by coordinates or catalog name.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "catalog_id": {
      "type": "string",
      "description": "Vizier catalog identifier (e.g. 'VII/233' or 'I/355')"
    },
    "object_name": {
      "type": "string",
      "description": "Object name around which to perform a cone search"
    },
    "radius_arcmin": {
      "type": "number",
      "description": "Cone search radius in arcminutes",
      "default": 5.0
    }
  },
  "required": [
    "catalog_id"
  ]
}
```

---
