# Tools list for SKA Data Archive MCP

The following tools are exposed by this server:

## Tool: `query_ska_datasets`
**Description**: Query metadata catalog for SKA-1 Low/Mid observation datasets.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "pipeline_run": {
      "type": "string",
      "description": "Pipeline execution ID"
    },
    "dataset_type": {
      "type": "string",
      "description": "Data product type (e.g., 'image_cube', 'toa_list')"
    }
  },
  "required": [
    "pipeline_run"
  ]
}
```

---
