**minibridge** is using [Viper](https://github.com/spf13/viper) and [Cobra](https://github.com/spf13/cobra) to expose all its flags (use `-h` option).

```console
minibridge aio -h
minibridge backend -h
minibridge frontend -h
```

Each flag can be passed as an environment variable, using the prefix `MINIBRIDGE` with the following procedure:

1. Get the flag name
2. Remove the prefix `--`
3. Replace all remaining `-` by `_`
4. Prefix with `MINIBRIDGE_`
5. Uppercase the env variable

### Example

Here is an example:

```console
--policer-http-bearer-token=X
```

can be passed as:

```
MINIBRIDGE_POLICER_HTTP_BEARER_TOKEN=X
```

> [!NOTE]
> This is useful when you need to start your
> [Secure MCP Server](Docker-Enable-TLS#with-a-client-that-connect-directly-to-an-https-mcp-server)
> by passing some environment variables to your Docker container
