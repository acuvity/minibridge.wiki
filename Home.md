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

## Learn more

[Deployment types](https://github.com/acuvity/minibridge/wiki/Deployments)

1. [Resources Integrity Check](https://github.com/acuvity/minibridge/wiki/Resources-Integrity-Check)

2. [Enforcing Policies with Rego](https://github.com/acuvity/minibridge/wiki/Enforcing-Policies-with-Rego)

3. [Run your MCP servers over the network](https://github.com/acuvity/minibridge/wiki/Run-your-MCP-servers-over-the-network)

4. [Secure Container Execution & Remote Deployment](https://github.com/acuvity/minibridge/wiki/Secure-Container-Execution-&-Remote-Deployment)
