# Subject Registry

Subjects live in the event bus manifest:

```text
agent-research-event-bus/config/pipelines.json
```

Each subject has:

- `enabled`
- `output_namespace`
- source-specific `queries`
- `tags`

Example:

```json
"mcp-tools": {
  "enabled": true,
  "output_namespace": "mcp-tools",
  "queries": {
    "web": "\"MCP tools\" OR \"Model Context Protocol\" OR \"MCP server\" agents",
    "linkedin": "\"MCP tools\" OR \"Model Context Protocol\" OR \"MCP server\" agents"
  },
  "tags": ["mcp", "tools", "model-context-protocol", "agents"]
}
```
