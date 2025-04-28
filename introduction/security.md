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
