# HTTP API

The optional `httpapi` package embeds agents and workflows in an HTTP server, generates OpenAPI, serves native SSE streams, and includes a typed Go client.

```go
server := httpapi.NewServer(httpapi.ServerConfig{Title: "my-service"})
if err := server.ExposeAgent(agent); err != nil { panic(err) }
// POST /agents/{id}/runs; GET /openapi.json
```

Run [http-server](https://github.com/tesh254/lebro/tree/main/examples/http-server) and [http-client](https://github.com/tesh254/lebro/tree/main/examples/http-client).

Own authentication, authorization, rate limits, body limits, and tenant context in application middleware. Independently deployed clients should call `CheckCompatibility`; incompatible major versions must not interoperate. See the [wire-format guide](https://github.com/tesh254/lebro/blob/main/docs/wire-format.md).
