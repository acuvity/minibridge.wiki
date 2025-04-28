# Minibridge: Lightweight Security Layer for MCP Servers

Minibridge sits transparently between your client tools (Agents) and MCP servers, adding essential security controls—such as SBOM generation and Rego policy enforcement—without altering the core MCP protocol. Each section below stands on its own, allowing you to pick and choose which features to adopt first.

---

## Example: Configuring Minibridge in your MCP Client

Suppose your client configuration originally specifies an MCP server like this:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```

To route requests through Minibridge (enabling SBOM checks, policy enforcement, etc.), update the entry:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "minibridge",
      "args": ["aio", "--", "uvx", "mcp-server-fetch"]
    }
  }
}
```

- **`minibridge aio --`**: Invokes Minibridge in “all-in-one” mode, wrapping the downstream tool.
- **`uvx mcp-server-fetch`**: The original fetch command, now executed inside Minibridge.

> [!IMPORTANT]
> Your client must be able to resolve the path of the binary.
> If you see an error like `MCP fetch: spawn minibridge ENOENT`, set the `command` parameter above to the full path of minibridge (`which minibridge` will give you the full path).

---

---

## 3. Run your MCP servers over the network

If your client supports the `http/sse` protocol (like Cursor, VSCode, etc.), just start Minibridge locally in `http/sse` mode like:

```console
minibridge --listen 127.0.0.1:8000 -- uvx mcp-server-fetch
```

Then configure your client to use http/sse like:

```json
{
  "mcpServers": {
    "fetch": {
      "url": "http://127.0.0.1:8000/sse"
    }
  }
}
```

If the client doesn't support `http/sse` (like Claude Desktop), you can leverage Minibridge's tunneling feature by running it in Web Socket mode locally (without TLS). This mode consist of two parts:

- `frontend`, this is where the client connect to using `stdio`
- `backend`, this is where the frontend connect to the backend running the actual tool

**Start the backend:**

```console
minibridge backend --listen 127.0.0.1:8080 -- uvx mcp-server-fetch
```

**Use the frontend:**

Then configure your client to use Minibridge as a gateway:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "minibridge",
      "args": ["frontend", "--backend", "ws://127.0.0.1:8080/ws"]
    }
  }
}
```

Congratulations, you have configured your Minibridge to communicate with another Minibridge over the network!

> [!CAUTION]
> Of course running tools over the network without any encryption (TLS) or authentication is not very secure. This is just to outline the overall communication process.

---
