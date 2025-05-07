# Lightweight Security Layer for MCP Servers

Minibridge sits transparently between your Agents and your MCP servers, adding essential security controls—such as SBOM generation and Rego policy enforcement—without altering the core MCP protocol. Each section below stands on its own, allowing you to pick and choose which features to adopt first.

Minibridge supports the following transports:

**Frontend (from client):**

- [stdio](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#stdio) for process to process communication
- [streamable http](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#streamable-http) for over the network communication (replaces the `http/sse` in newer protocol versions)
- [http/sse](https://modelcontextprotocol.io/specification/2024-11-05/basic/transports#http-with-sse) for backward compatibility

**Backend (to server):**

- [stdio](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#stdio) for process to process communication
- [http/sse](https://modelcontextprotocol.io/specification/2024-11-05/basic/transports#http-with-sse) for backward compatibility

> [!NOTE]
> Frontend and Backend communicate over a WebSocket. Any client that supports WebSockets can connect directly to the Backend without using Frontend as a relay.

## Learn more

Check the sidebar menu to continue learning about Minibridge.
