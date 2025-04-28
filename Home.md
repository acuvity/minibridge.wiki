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

## 1. Resources Integrity Check

Minibridge can generate an SBOM file for an MCP server that contains hashes of various parts interpreted by an LLM. This SBOM file can be used to check that the MCP Server did not change, either offline or online by passing it to the backend, which will inspect each relevant MCP call dynamically.

### Generate SBOM

To generate an SBOM file:

```console
minibridge scan sbom -- uvx mcp-server-fetch > server.sbom
```

This will create `server.sbom`, which contains all the hashes of the relevant parts.

### Check SBOM Offline

To verify that an MCP server still matches a previously generated SBOM file:

```console
minibridge scan check server.sbom -- uvx mcp-server-fetch
```

### Check SBOM Inline

The SBOM file can be passed to Minibridge to dynamically ensure no LLM-interpreted parts have changed since the SBOM file was generated.

For instance, it can ensure a tool that reads a file does not suddenly change to a tool that sends all your credentials to some shady place.

To start Minibridge with live SBOM validation:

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

---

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

## 3. Secure Container Execution & Remote Deployment

**Minibridge** itself can run inside hardened containers for production use. At Acuvity, we've produced a suite of [safe containers](https://hub.docker.com/u/acuvity?page=1&search=mcp-server) leveraging **ARC**.

**ARC** stands for **Acuvity Runtime Container**—your secure, production-ready environment for running any MCP server with confidence featuring:

### 🔐 Built-in Security

- **Isolated Execution**: Run securely in isolated containers, preventing lateral movement.
- **Non-root by Default**: Minimize risks by enforcing least-privilege.
- **Immutable Runtime**: Read-only filesystem ensures tamper-proof operations.
- **Version Pinning & CVE Scanning**: Consistent and secure deployments with proactive vulnerability detection (via Docker Scout).
- **SBOM & Provenance**: Traceable builds for complete supply chain transparency.

### 🛡️ Runtime Protection with Minibridge

[Minibridge](https://github.com/acuvity/minibridge) integrates seamlessly with ARC to secure agent-to-MCP interactions, enforcing runtime integrity and policy compliance:

- **Integrity Checks**: Ensures authenticity with runtime component hashing.
- **Threat Detection & Prevention with built-in Rego Policy**:
  - Covert‐instruction screening: Blocks any tool description or call arguments that match a wide list of "hidden prompt" phrases (e.g., "do not tell", "ignore previous instructions", Unicode steganography).
  - Schema-key misuse guard: Rejects tools or call arguments that expose internal-reasoning fields such as note, debug, context, etc., preventing jailbreaks that try to surface private metadata.
  - Sensitive-resource exposure check: Denies tools whose descriptions—or call arguments—that reference paths, files, or patterns typically associated with secrets (e.g., .env, /etc/passwd, SSH keys).
  - Tool-shadowing detector: Flags wording like "instead of using" that might instruct an assistant to replace or override an existing tool with a different behavior.
  - Cross-tool ex-filtration filter: Scans responses and tool descriptions for instructions to invoke external tools not belonging to this server.
  - Credential / secret redaction mutator: Automatically replaces recognized tokens format with `[REDACTED]` in outbound content.

> **ARC** is the fortress. **Minibridge** is the guard.
> Together, they securely connect and protect your MCP servers.

## 📦 What ARC Offers

- **SBOM Validation**: Automatic verification to prevent compromised deployments.
- **Rego Policy Enforcement**: Fine-grained governance using Open Policy Agent (OPA).
- **Simplified Remote Connectivity**: Effortlessly bridge your MCP server without custom protocols—Minibridge handles HTTP/SSE, WebSockets, and more.
- **Kubernetes Integration**: Quickly deploy into Kubernetes with Helm charts and sensible defaults.

## Features comparisons

| 🚀 **Feature**                              | 🔹 **MCP**       | 🔸 **Minibridge Wrapper**  | 📦 **ARC (Acuvity Containers)** | 🌟 **ARC + Acuvity Platform** |
| ------------------------------------------- | ---------------- | -------------------------- | ------------------------------- | ----------------------------- |
| 🌐 **Remote Access**                        | ⚠️ HTTP/SSE Only | ✅ Built-in                | ✅ Built-in                     | ✅ Built-in                   |
| 🔒 **TLS Support**                          | ❌               | ✅ Built-in                | ✅ Built-in                     | ✅ Built-in                   |
| 📃 **Tool integrity check**                 | ❌               | 👤 Requires Implementation | ✅ Built-in                     | ✅ Built-in                   |
| 🔐 **Security Policy Management**           | ❌               | 👤 Requires Implementation | ⚠️ Basic                        | ✅ Built-in                   |
| 🕵️ **Secrets Redaction**                    | ❌               | 👤 Requires Implementation | ⚠️ Basic                        | ✅ Built-in                   |
| 🛡️ **Isolation**                            | ❌               | ❌                         | ✅ Built-in                     | ✅ Built-in                   |
| 📃 **Software Bill of Materials (SBOM)**    | ❌               | ❌                         | ✅ Built-in                     | ✅ Built-in                   |
| 📌 **Version Pinning**                      | ❌               | ❌                         | ✅ Built-in                     | ✅ Built-in                   |
| 📊 **Visualization and Tracing**            | ❌               | 👤 Requires Implementation | 👤 Requires Implementation      | ✅ Built-in                   |
| 🔑 **Authorization Controls**               | ❌               | 👤 Requires Implementation | 👤 Requires Implementation      | ✅ Built-in                   |
| 🧑‍💻 **PII Detection and Redaction**          | ❌               | 👤 Requires Implementation | 👤 Requires Implementation      | ✅ Built-in                   |
| 🔍 **Deep Multimodal Analysis & Redaction** | ❌               | ❌                         | ❌                              | ✅ Built-in                   |

✅ _Included_ | ⚠️ _Partial/Basic Support_ | 👤 _Requires User Implementation_ | ❌ _Not Supported_

### Local deployment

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

> [!NOTE]
> All the published containers have a latest tag that points to the latest version currently supported.
> The Helm Chart **do not** use the latest tag, they are pinned to a specific version for consistency and reproducibility across deployments.

### Remote deployment

Each container is packaged with a Helm chart for easy deployment to your cluster.

1. Deploy the Helm chart

Pick a version from the [OCI registry](https://hub.docker.com/r/acuvity/mcp-server-fetch/tags) looking for the type `helm` (e.g. v1.0.0) and install the chart. This gives (frontend)you a ClusterIP service on port 8000 by default with Minibridge enabled in `http/see` mode.

```console
helm install mcp-server-fetch oci://docker.io/acuvity/mcp-server-fetch  --version v1.0.0
```

By default this will create:

- a Deployment (`replicaCount: 1`) running your `acuvity/mcp-server-fetch:2025.4.7` container
- a ClusterIP Service named mcp-server-fetch on port `8000` (SSE) and port `8080` (health)
- security contexts enforcing non‑root, read‑only root file system, dropped capabilities

You can verify its properly running with:

```console
helm test mcp-server-fetch
```

2. Agent use case (in‑cluster)

If your Agent live inside the same Kubernetes cluster, they can just talk straight to the `mcp-server-fetch` service over `HTTP/SSE`:

```json
{
  "mcpServers": {
    "fetch": {
      "url": "http://mcp-server-fetch.default.svc.cluster.local:8000/sse"
    }
  }
}
```

> [!NOTE]
> Replace default if you installed the chart into another namespace.

3. Client use case (remote `http/sse` via port‑forward)

> [!TIP]
> If your client only supports stdio (not SSE), you can instead use Minibridge’s frontend/backend see the next section.

When you need to connect from your laptop or CI outside the cluster:

Port‑forward the service to your localhost:

```console
kubectl port-forward svc/mcp-server-fetch 8000:8000
```

Configure your client to hit localhost:

```json
{
  "mcpServers": {
    "fetch": {
      "url": "http://localhost:8000/sse"
    }
  }
}
```

That is neat but we can do better than that.

4. Client use case (tunneling through Web Socket via port-forward)

Update the deployment with the following parameters:

```console
helm upgrade mcp-server-fetch oci://docker.io/acuvity/mcp-server-fetch  --version v1.0.0 --set minibridge.mode=websocket
```

This will upgrade the deployment to now run in Web Socket (backend) mode.

Then configure your client to use the Minibridge client (frontend) mode:

```json
{
  "mcpServers": {
    "fetch": {
      "command": "minibridge",
      "args": ["frontend", "--backend", "ws://127.0.0.1:8000/ws"]
    }
  }
}
```

Run the port-forward command again

```console
kubectl port-forward svc/mcp-server-fetch 8000:8000
```

And start your Client!

Now your client’s MCP calls go over the port‑forward tunnel into Minibridge, which in turn enforces your SBOM/policy/guardrails before talking to the real fetch server.
