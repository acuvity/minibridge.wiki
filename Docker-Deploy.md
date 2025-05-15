To deploy a Secure MCP Server using docker, simply use the following JSON definition:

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

The Secure MCP Server expose a **Minibridge AIO** and you can specify all the Minibridge arguments via an environment variable.

> [!TIP]
> Take a look at how to pass [arguments](Arguments)
