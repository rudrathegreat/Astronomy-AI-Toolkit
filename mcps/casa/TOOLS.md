# Tools list for CASA Task Executor MCP

The following tools are exposed by this server:

## Tool: `list_casa_tasks`
**Description**: List all available CASA tasks in the local installation.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {}
}
```

---
## Tool: `run_casa_task`
**Description**: Execute a specific CASA task (e.g. 'clean', 'flagdata') with parameters.
**JSON Schema Input**:
```json
{
  "type": "object",
  "properties": {
    "task_name": {
      "type": "string",
      "description": "Name of the task to run"
    },
    "args": {
      "type": "object",
      "description": "Dictionary of arguments to pass to the task"
    }
  },
  "required": [
    "task_name",
    "args"
  ]
}
```

---
