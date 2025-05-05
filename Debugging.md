When running the Secure MCP Server, you can pass an additional variable to change the log level of Minibridge:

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
        "-e",
        "MINIBRIDGE_LOG_LEVEL=debug",
        "docker.io/acuvity/mcp-server-fetch:2025.4.7"
      ]
    }
  }
}
```

> [!NOTE]
> See all [Flags & Environment variables](Flags-&-Environment-Variables)
> related to Minibridge.
