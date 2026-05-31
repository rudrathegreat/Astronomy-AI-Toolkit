# Tools list for FITS Inspector MCP

The following tools are exposed by this server:

## Tool: `inspect_fits_header`
**Description**: Extract and search keys in a FITS file header.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "file_path": {
      "type": "string",
      "description": "Absolute path to the local FITS file"
    },
    "hdu_index": {
      "type": "integer",
      "description": "HDU block index (usually 0 for primary)",
      "default": 0
    }
  },
  "required": [
    "file_path"
  ]
}
```

---
## Tool: `get_fits_summary`
**Description**: Get shape, dimensions, and standard properties of columns in binary tables.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "file_path": {
      "type": "string",
      "description": "Absolute path to the FITS file"
    }
  },
  "required": [
    "file_path"
  ]
}
```

---
