# Tools list for ESA Science Archive MCP

The following tools are exposed by this server:

## Tool: `query_gaia`
**Description**: Execute ADQL queries against the Gaia DR3 catalog.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "adql_query": {
      "type": "string",
      "description": "ADQL string (e.g. 'SELECT TOP 10 source_id, ra, dec, parallax FROM gaiadr3.gaia_source WHERE parallax > 10')"
    }
  },
  "required": [
    "adql_query"
  ]
}
```

---
