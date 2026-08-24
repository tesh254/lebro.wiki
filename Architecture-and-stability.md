# Architecture and stability

The module root is a stable façade; runtime implementation lives under `internal/runtime`. Optional integrations are separate packages, so a small application does not pull in HTTP, MCP, channels, voice, or UI dependencies it does not use.

```text
lebro/             stable public contracts and constructors
internal/runtime/  execution, schema, storage, vector, and RAG implementation
jsonschema/        optional JSON Schema compiler
httpapi/ mcp/      optional protocol boundaries
channels/ voice/   optional product integrations
studio/ evals/     optional developer and quality tooling
examples/          runnable documentation
```

Read the [stability policy](https://github.com/tesh254/lebro/blob/main/docs/stability.md). Prefer additive schema changes, preserve tool IDs and public error classifications, and document migrations for stored data or protocols.
