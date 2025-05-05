Minibridge has been designed to be flexible. In this section, we will try different authentication mechanism:

1. **A basic authentication**: the Client starts with a username/password and the policer decides to authorize (or not) the call to the backend
2. **A passthrough**: Considering the Client has its own authentication mechanism, the frontend pass the credentials to the backend which decides to authorize (or not) the traffic
3. **Using a JWT**

### Basic authentication

This is the simpliest example to showcase how you can leverage a basic authentication passed to the Minibridge backend.
The policer will verify that the frontend is coming with a username "bob" and a password "secret"

Simple Rego policy:

```Rego
package main

import rego.v1

reasons contains "invalid credentials" if {
	input.agent.password != "secret"
}

allow if {
	count(reasons) == 0
}
```

Backend:

```console
minibridge backend --listen :8000 --tls-server-cert=/tmp/certs/server.crt --tls-server-key=/tmp/certs/server.key --policer-type rego --policer-rego-policy /tmp/example.rego -- uvx mcp-server-fetch
```

Frontend:

```console
{
    "mcpServers": {
        "acuvity-mcp-server-fetch": {
            "command": "/Users/chris/Dev/gopath/bin/minibridge",
            "args": [
                "frontend",
                "--backend",
                "wss://127.0.0.1:8000/ws",
                "--tls-client-backend-ca",
                "/tmp/certs/server.crt",
                "--agent-user",
                "bob",
                "--agent-pass",
                "secret"
            ]
        }
    }
}
```
