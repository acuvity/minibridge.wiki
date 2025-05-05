Using them in your client (for example Claude desktop) is as simple as:

```json
{
  "mcpServers": {
    "acuvity-mcp-server-fetch": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "--read-only",
        "acuvity/mcp-server-fetch:2025.4.7"
      ]
    }
  }
}
```
