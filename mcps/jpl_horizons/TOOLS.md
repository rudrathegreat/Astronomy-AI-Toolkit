# Tools list for JPL Horizons MCP

The following tools are exposed by this server:

## Tool: `get_ephemeris`
**Description**: Retrieve observer table for a solar system body.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "target_id": {
      "type": "string",
      "description": "Body ID (e.g. '599' for Jupiter, '399' for Earth)"
    },
    "location": {
      "type": "string",
      "description": "Observing location (e.g. '500@399' for geocentric)"
    },
    "start_time": {
      "type": "string",
      "description": "Start time (YYYY-MM-DD)"
    },
    "stop_time": {
      "type": "string",
      "description": "Stop time (YYYY-MM-DD)"
    },
    "step_size": {
      "type": "string",
      "description": "Step interval (e.g. '1d', '1h')"
    }
  },
  "required": [
    "target_id",
    "start_time",
    "stop_time"
  ]
}
```

---
