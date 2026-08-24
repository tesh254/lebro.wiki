# MCP

The optional `mcp` package bridges Lebro tools, agents, and workflows with MCP. Servers expose nothing by default—applications explicitly allow-list every capability.

```go
server := mcp.NewServer(mcp.ServerConfig{Implementation: implementation})
if err := server.ExposeTool(tool); err != nil { panic(err) }
return server.Run(ctx, &mcpsdk.StdioTransport{})
```

For stdio hosts, write logs to stderr, never stdout. `mcp.Client` discovers remote tools and adapts them to `lebro.Tool`; registering those in a normal registry preserves local validation. Remote IDs are namespaced by server name.

Run [mcp-server](https://github.com/tesh254/lebro/tree/main/examples/mcp-server), [mcp-client](https://github.com/tesh254/lebro/tree/main/examples/mcp-client), or [mcp-client-command](https://github.com/tesh254/lebro/tree/main/examples/mcp-client-command). Read the [MCP guide](https://github.com/tesh254/lebro/blob/main/docs/mcp.md).
