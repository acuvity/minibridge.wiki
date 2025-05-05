### Generate a Server Certificate

For the sake of this example, let's create a simple self signed certificate using [openssl](https://github.com/openssl/openssl)

```console
mkdir -p /tmp/certs && cd/tmp/certs
```

> [!TIP]
> If you also think openssl is too complicated, we recommend to use [tg](https://github.com/acuvity/tg) which is a simple
> TLS generator CLI: `tg cert --name server --ip 127.0.0.1 --dns localhost`
> Otherwise, see the steps below...

Configure openssl:

```console
cat minibridge.cnf
[ req ]
default_bits       = 2048
prompt             = no
default_md         = sha256
req_extensions     = req_ext
distinguished_name = dn

[ dn ]
CN = your.domain.com

[ req_ext ]
subjectAltName = @alt_names

[ alt_names ]
DNS.1   = localhost
IP.1    = 127.0.0.1
```

Generate the private key:

```console
openssl ecparam -name prime256v1 -genkey -noout | \
  openssl ec -out server.key
```

Generate the certificate:

```console
openssl req -x509 -key server.key -out server.crt -days 365 \
  -config minibridge.cnf -extensions req_ext
```

This step generated `server.key` and `server.crt` in `/tmp/certs` that can be mounted in our Secure MCP Server.

#### With a Client that connect directly to an HTTPS MCP Server

Some clients already have the ability to communicate with an HTTPS server (ex: Visual Studio Code).
In that case, you can simply start your MCP Server with the TLS configuration:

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
        "MINIBRIDGE_TLS_SERVER_CERT=/certs/server.crt",
        "-e",
        "MINIBRIDGE_TLS_SERVER_KEY=/certs/server.key",
        "-v",
        "/tmp/certs:/certs",
        "docker.io/acuvity/mcp-server-fetch:2025.4.7"
      ]
    }
  }
}
```

> [!NOTE]
> Your Client needs to trust the server certificate or its signing Certificate Authority.

#### With a Client which can NOT connect to an HTTPS MCP Server

Some other Clients (ex: Claude - See [Github Discussion](https://github.com/orgs/modelcontextprotocol/discussions/16)) don't support a direct connexion to your Secure MCP Server.
In that case, you will need to spawn a Minibridge backend for your MCP Server and an Minibridge frontend for your client.

Minibridge Backend:

```console
docker run --rm --read-only -p 8000:8000 \
    -e MINIBRIDGE_MODE=backend \
    -e MINIBRIDGE_TLS_SERVER_CERT=/certs/server.crt \
    -e MINIBRIDGE_TLS_SERVER_KEY=/certs/server.key \
    -v /tmp/certs:/certs \
    docker.io/acuvity/mcp-server-fetch:2025.4.7
```

Minibridge Fontend:

> [!NOTE]
> The concept is similar to [running the MCP server over a private network](Run-MCP-servers-over-private-network#without-httpsse-support).
> In this case, the minibridge frontend will connect to the minibridge backend using a secure websocket connection `wss://`

```json
{
  "mcpServers": {
    "acuvity-mcp-server-fetch": {
      "command": "minibridge",
      "args": [
        "frontend",
        "--backend",
        "wss://127.0.0.1:8000/ws",
        "--tls-client-backend-ca",
        "/tmp/certs/server.crt"
      ]
    }
  }
}
```

> [!NOTE]
> Today, you should run one minibridge frontend per minibridge backend.
