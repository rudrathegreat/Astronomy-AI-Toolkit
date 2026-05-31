# Tools list for Astronomy Notebook Kernel MCP

The following tools are exposed by this server:

## Tool: `run_code_cell`
**Description**: Run a block of Python code in the persistent notebook session.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "code": {
      "type": "string",
      "description": "Python code block to execute"
    }
  },
  "required": [
    "code"
  ]
}
```

---
## Tool: `get_kernel_state`
**Description**: List variables, imports, and execution states currently in memory.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {}
}
```

---
