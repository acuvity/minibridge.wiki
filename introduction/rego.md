## 2. Enforcing Policies with Rego

Leverage [Open Policy Agent (OPA)](https://www.openpolicyagent.org/) and Rego policies to codify governance rules against incoming or outgoing MCP messages.

A Rego policy **must** always start with **package main** and can expose

- `allow`, boolean to allow or deny the MCP message (required)
- `reasons`, a list of string that is used to provided information if not allowed (optional)
- `mcp`, an eventual mutation of the `input.mcp` object

> [!NOTE] > `allow` must be returned for a policy to be valid

The `input` passed to the policy is composed of

- `input.type`: `Request` | `Response`, MCP client request or server response
- `input.agent`: caller information (used for authentication later)
- `input.mcp`: the content of the MCP call

1. **Write a simple policy to deny access to a specific tool** (e.g., `simple.rego`):

Using [MCP specification](https://modelcontextprotocol.io/specification/2025-03-26/server/tools#listing-tools) you can write a policy that will allow only tools named `fetch`.

```rego
# https://play.openpolicyagent.org/p/fcIRIMahjs
package main

import rego.v1

# Deny any tool whose name is not "fetch"
reasons contains "you can only use fetch" if {
	some tool in input.mcp.result.tools
	tool.name != "fetch"
}

allow if {
	count(reasons) == 0
}

```

Update your Claude Desktop configuration like:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "minibridge",
      "args": [
        "aio",
        "--policer-type",
        "rego",
        "--policer-rego-policy",
        "/path/to/simple.rego",
        "--",
        "uvx",
        "mcp-server-fetch"
      ]
    }
  }
}
```

Restart your client; everything should still work properly.

Now if you update the configuration to use another tool instead of `fetch`

```json
{
  "mcpServers": {
    "fetch": {
      "command": "minibridge",
      "args": [
        "aio",
        "--policer-type",
        "rego",
        "--policer-rego-policy",
        "/path/to/simple.rego",
        "--",
        "uvx",
        "mcp-server-time",
        "--local-timezone",
        "UTC"
      ]
    }
  }
}
```

Restart your client; ask it to list the tools, you should see no tools at all!

If you look at your client logs (example: Claude Desktop), you can find:

```log
2025-04-19T20:41:58.081Z [info] [fetch] Message from server: {"jsonrpc":"2.0","id":4,"error":{"code":451,"message":"request blocked: you can only use fetch"}}
```

Congratulations, you wrote your first Rego policy!!!

2. Writing a policy to filter tool calls

Given [MCP specification](https://modelcontextprotocol.io/specification/2025-03-26/server/tools#calling-tools) for tool use, create a `restrict-url.rego` as:

```Rego
# https://play.openpolicyagent.org/p/rXaL9fM0CZ
package main

import rego.v1

allowed_urls := {"https://acuvity.ai"}

# Look for tool/calls, fetch method and url argument parameter
reasons contains msg if {
	input.mcp.method == "tools/call"
	input.mcp.params.name == "fetch"
	url := input.mcp.params.arguments.url
	not url in allowed_urls
	msg := sprintf("fetch to URL '%s' is not allowed", [url])
}

allow if {
	count(reasons) == 0
}
```

Change back the Claude Desktop configuration as:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "minibridge",
      "args": [
        "aio",
        "--policer-type",
        "rego",
        "--policer-rego-policy",
        "/path/to/restrict-url.rego",
        "--",
        "uvx",
        "mcp-server-fetch"
      ]
    }
  }
}
```

Restart your client, and try to use the `fetch` tool to get the content of `https://google.com`, this will fail with the following message:

```log
Error executing code: MCP error 451: request blocked: fetch to URL 'https://www.google.com' is not allowed
```

Congratulations! You wrote your second Rego policy!

Of course there is more power full policies that can be written.
You can find more examples in the [minibridge](https://github.com/acuvity/minibridge/tree/main/examples/policer-rego) repository.
