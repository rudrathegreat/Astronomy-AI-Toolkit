# Tools list for AstroPy Computation Engine MCP

The following tools are exposed by this server:

## Tool: `convert_coords`
**Description**: Convert coordinates between ICRS, Galactic, and Ecliptic systems.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "ra": {
      "type": "string",
      "description": "Right ascension in sexagesimal or decimal degrees"
    },
    "dec": {
      "type": "string",
      "description": "Declination in sexagesimal or decimal degrees"
    },
    "from_frame": {
      "type": "string",
      "description": "Source frame ('icrs', 'galactic', 'barycentrictrueecliptic')"
    },
    "to_frame": {
      "type": "string",
      "description": "Target frame ('icrs', 'galactic', 'barycentrictrueecliptic')"
    }
  },
  "required": [
    "ra",
    "dec",
    "from_frame",
    "to_frame"
  ]
}
```

---
## Tool: `convert_time`
**Description**: Convert astronomical time representations.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "time_str": {
      "type": "string",
      "description": "Input time value (e.g. ISO string or float MJD)"
    },
    "from_format": {
      "type": "string",
      "description": "Input format ('iso', 'mjd', 'unix')"
    },
    "to_format": {
      "type": "string",
      "description": "Output format ('iso', 'mjd', 'unix')"
    },
    "scale": {
      "type": "string",
      "description": "Time scale ('utc', 'tai', 'tt', 'tdb')",
      "default": "utc"
    }
  },
  "required": [
    "time_str",
    "from_format",
    "to_format"
  ]
}
```

---
