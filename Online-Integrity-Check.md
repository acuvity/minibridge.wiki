### Check SBOM Inline

The SBOM file can be passed to Minibridge to dynamically ensure no LLM-interpreted parts have changed since the SBOM file was generated.

For instance, it can ensure a tool that reads a file does not suddenly change to a tool that sends all your credentials to some shady place.

First, generate an SBOM file for your MCP Server:

```console
minibridge scan sbom -- uvx mcp-server-fetch > server.sbom
```

This will create `server.sbom`, which contains all the hashes of the relevant parts.

Then, start Minibridge with live SBOM validation in your Client:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "minibridge",
      "args": ["aio", "--sbom", "server.sbom", "--", "uvx", "mcp-server-fetch"]
    }
  }
}
```

You can try to alter `server.sbom`, and for the `fetch` hash, if you restart your client and ask for the list of tools, it will not list fetch. In your client logs, you will see:

```log
2025-04-19T21:03:54.255Z [info] [fetch] Message from server: {"jsonrpc":"2.0","id":2,"error":{"code":451,"message":"'fetch': hash mismatch"}}
```
