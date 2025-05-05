The Secure MCP Servers have a built-in policer which is disabled by default.

You can specify turn on the enforcement of the policer or specify your rego file

```json
{
  "mcpServers": {
    "acuvity-mcp-server-fetch": {
      "command": "docker",
      "args": [
        "run",
        "-e",
        "MINIBRIDGE_POLICER_ENFORCE=true",
        "-i",
        "--rm",
        "--read-only",
        "docker.io/acuvity/mcp-server-fetch:2025.4.7"
      ]
    }
  }
}
```

Or, you can specify your own rego implementation.

Given the same example as in section "[Enforcing Policies with Rego](Enforcing-Policies-with-Rego)", you can define a file in `/tmp/example.rego` and replace the current `policy.rego` file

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

You need to enable the policer enforcement and mount your rego file to replace the embedded `policy.rego`.

```json
{
  "mcpServers": {
    "acuvity-mcp-server-fetch": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "--read-only",
        "-e",
        "MINIBRIDGE_LOG_LEVEL=debug",
        "-v",
        "/tmp/example.rego:/policy.rego",
        "docker.io/acuvity/mcp-server-fetch:2025.4.7"
      ]
    }
  }
}
```
