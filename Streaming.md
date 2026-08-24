# Streaming

Lebro supports token and event streams with cancellation propagation. Give every stream a deadline and close it when the client disconnects; closing a stream cancels its run.

Run [streaming](https://github.com/tesh254/lebro/tree/main/examples/streaming). [[HTTP API]] documents native SSE and typed-client behavior. Never send logs over MCP stdio or an SSE response body.
