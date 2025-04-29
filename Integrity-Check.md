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

### Dump everything

Dump all the tools, prompts, resources and resource templates of a particular
MCP Server.

For example:

    minibridge scan dump -- npx @modelcontextprotocol/server-everything
