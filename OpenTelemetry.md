Minibridge support OpenTelemetry and can be configured to export spans using the
OTEL [standard env variables](https://opentelemetry.io/docs/specs/otel/configuration/sdk-environment-variables/)

For example, to start Minibridge with OTEL support over GRPC:

> [!NOTE]
> You must have an OpenTelemetry server running

```console
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:14318 \
    ./minibridge aio --listen :8000 -- uvx mcp-server-fetch
```

![otel](https://github.com/acuvity/minibridge/blob/main/assets/imgs/otel.png?raw=true)
