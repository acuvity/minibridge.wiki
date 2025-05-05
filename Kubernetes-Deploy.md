Each container is packaged with a Helm chart for easy deployment to your cluster.

> [!NOTE]
> All the published containers have a latest tag that points to the latest version currently supported.
> The Helm Chart **do not** use the latest tag, they are pinned to a specific version for consistency and reproducibility across deployments.

#### Deploy the Helm chart

Pick a version from the [OCI registry](https://hub.docker.com/r/acuvity/mcp-server-fetch/tags) looking for the type `helm` (e.g. 1.0.0) and install the chart. This gives (frontend)you a ClusterIP service on port 8000 by default with Minibridge enabled in `http/see` mode.

```console
helm install mcp-server-fetch oci://docker.io/acuvity/mcp-server-fetch  --version 1.0.0
```

By default this will create:

- a Deployment (`replicaCount: 1`) running your `acuvity/mcp-server-fetch:2025.4.7` container
- a ClusterIP Service named mcp-server-fetch on port `8000` (SSE) and port `8080` (health)
- security contexts enforcing non‑root, read‑only root file system, dropped capabilities

You can verify its properly running with:

```console
helm test mcp-server-fetch
```

#### Agent use case (in‑cluster)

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

#### Client use case (remote `http/sse` via port‑forward)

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

#### Client use case (tunneling through Web Socket via port-forward)

Update the deployment with the following parameters:

```console
helm upgrade mcp-server-fetch oci://docker.io/acuvity/mcp-server-fetch  --version 1.0.0 --set minibridge.mode=websocket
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
