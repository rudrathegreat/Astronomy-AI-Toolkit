# Tools list for NASA ADS MCP

The following tools are exposed by this server:

## Tool: `search_ads`
**Description**: Search NASA ADS for papers using standard keyword, author, or year queries.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "query": {
      "type": "string",
      "description": "Solr search query (e.g. 'author:\"Reardon, M.\" year:2021')"
    },
    "rows": {
      "type": "integer",
      "description": "Number of results to return (max 100)",
      "default": 20
    }
  },
  "required": [
    "query"
  ]
}
```

---
## Tool: `get_bibtex`
**Description**: Retrieve BibTeX citation code for a given ADS Bibcode.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "bibcode": {
      "type": "string",
      "description": "The unique 19-character ADS bibcode (e.g. '2021MNRAS.507.2137R')"
    }
  },
  "required": [
    "bibcode"
  ]
}
```

---
