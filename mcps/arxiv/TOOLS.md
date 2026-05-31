# Tools list for arXiv MCP

The following tools are exposed by this server:

## Tool: `search_arxiv`
**Description**: Query arXiv for papers matching title, author, or category.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "query": {
      "type": "string",
      "description": "Search term (e.g. 'abs:\"gravitational wave background\" AND cat:astro-ph.HE')"
    },
    "max_results": {
      "type": "integer",
      "description": "Maximum number of papers to return",
      "default": 10
    }
  },
  "required": [
    "query"
  ]
}
```

---
