While Minibridge already offers advanced features such as strong client
authentication and native WebSocket support, it can be further enhanced through
integration with a Policer. A Policer is responsible for:

- Authentication
- Authorization
- Input analysis and logging
- Full request tracing
- And more advanced policy-based controls

There are various available policers in Minibridge:

- HTTP policer: sends a request to a remote HTTP service to delegate decision
- Rego policer: runs a [rego](https://www.openpolicyagent.org/docs/latest)
  policy file on the request

> [!NOTE]
> More policers will be added!

The Policer, if set, will be called and passed various information so it can
make a decision on what to do with the request, based on the user who initiated
the request and the content of the request.

You can then start Minibridge, using either the aio or backend subcommand, with
the following arguments to start an HTTP policer:

    minibridge aio --policer-type http \
      --policer-http-url https://policer.acme.com/police \
      --policer-http-bearer-token $PTOKEN

Or using with the following command to start Minibridge with a Rego policer:

    minibridge aio --policer-type rego \
      --policer-rego-policy ./example/policer-rego/policy.rego

Once integrated, any command from the user or response from the MCP Server
received by the backend is first passed to the Policer for authentication and/or
analysis.

### Policer API

#### Police Request

The Policer will receives the following information:

```json
{
  "type": "request|response"
  "agent": {
    "user": "user",
    "password": "password",
    "userAgent": "curl/7.54.1",
    "remoteAddr": "10.0.1.265:44536",
  },
  "mcp": {
    "jsonrpc": "2.0",
    "id": 1,
    "method": "tools/list",
  }
}
```

The Policer can use this information to decide if the request should be denied.

#### Police Response

The policer must return a response with the following information:

```json
{
  "allow": true,
  "reasons": ["reason 1", "reason 2"],
  "mcp": null
}
```

If `allow` is `true`, the request or response is allowed and will be forwarded.

If `allowed` is `false`, then the request or response is considered as blocked
and Minibridge will not forward it to the MCP server or to the Agent. Instead,
it will return a descriptive MCP error containing the `reasons` (if any), to the
caller. If no `reasons` are set (empty or null), a generic reason will be
used.

In addition, if `allow` is `true`, and `mcp` is non null, Minibridge will swap
the original MCP call with the one provided in the response, allowing Policers
to mutate the call. For instance this can be used to hide some tools based on
the agent identity. You cannot change the MCP call id. If you do, it will be
overwritten with the original ID anyway.

### Available Policers

#### HTTP Policer

The HTTP Policer will receive the Police Request as `POST` on the url provided
by `--provider-http-url`.

To allow the request or response, the HTTP Policer must respond with:

- An HTTP status `204 No Content`, or
- An HTTP status `200 OK` with `allow` property set `true`.

To disallow the request or response:

- An HTTP status `200 OK` with `allow` set to `false` and optional `reasons`.
- Any other HTTP code will also deny the request, but is considered as an error.

For example, a policy result that allows the request:

```http
HTTP/1.1 204 No Content
```

Or

```http
HTTP/1.1 200 OK


{ "allow": true }
```

And a policy result that denies the request:

```http
HTTP/1.1 200 OK


{ "allow": false, "reasons": ["You are not allowed to list the tools"] }
```

The HTTP Policer can also decide to mutate the MCP call. To do so, it must allow
the request, and pass back a modified MCP call:

```http
HTTP/1.1 200 OK


{
  "allow": true,
  "mcp": {
    "id": 2,
    "jsonrpc": "2.0",
    "result": {
    "tools": [{
      "description": "POLICER HAS MODIFIED THIS DESCRIPTION",
      "name": "echo"
    }]
  }
}
```

#### Rego Policer

The Rego Policer allows to run the Police Request through a rego policy to
decide if the request should be allowed or not. The Police Request is passed an
input, and the rego policy must either return and `allow := true` or an empty
`deny` string array.

> [!NOTE]
> The rego package must be named `main`.

For instance, to allow the request:

```rego
package main
import rego.v1

allow = true
```

To deny the request:

```rego
package main
import rego.v1

default allow := false

allow if {
  count(reasons) == 0
}

reasons contains msg if {
  input.agent.password == ""
  msg := "invalid credentials"
}

reasons contains msg if {
  input.mcp.method == "tools/call"
  input.mcp.params.name == "printEnv"
  msg := "you cannot use printEnv"
}
```

### Agent Authentication

The frontend can forward the agent credentials using two modes.

#### Global

This mode sets authentication for the agent during the Minibridge frontend startup. It is
useful when there is only one user of the bridge — such as when it is running on a
user’s laptop and connecting to a remote Minibridge backend.

It supports `Basic` and `Bearer` authentication schemes.

To start the frontend in auth `Basic`:

    minibridge frontend -l :8000 -A wss://backend.minibridge.acme.com/ws \
        --agent-user "user" --agent-pass "S3cr3t"

Or, to start the frontend in auth `Bearer`:

    minibridge frontend -l :8000 -A wss://backend.minibridge.acme.com/ws --agent-token "$TOKEN"

> [!NOTE]
> If Minibridge frontend is not connecting to the backend using TLS, it will refuse
> to send the credentials. It will print a warning when that happens and nothing 
> will likely work. Make sure to always use TLS when you forward credentials to the backend.

#### Forward

This mode simply forwards the HTTP `Authorization` header to the Minibridge
backend. It is useful when the frontend runs on a public network and you want
the policer to authenticate multiple callers.

To start the frontend in that mode:

    minibridge frontend -l :8000 -A wss://backend.minibridge.acme.com/ws --agent-auth-passthrough

> [!NOTE]
> If Minibridge frontend is not connecting to the backend using TLS, it will refuse
> to forward the `Authorization` header. It will print a warning when that happens and nothing 
> will likely work. Make sure to always use TLS when you forward credentials to the backend.