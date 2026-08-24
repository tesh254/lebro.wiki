# Get started

Lebro is a Go framework for AI agents and workflows. Start with a schema-validated tool loop and add durable storage, retrieval, schedules, or observability as needed.

## Requirements and install

Lebro requires Go **1.26.5** or newer. Its `toolchain` directive works with `GOTOOLCHAIN=auto`.

```sh
go version
go get github.com/tesh254/lebro@latest
```

Use a tagged version for production once releases are published:

```sh
go get github.com/tesh254/lebro@v0.1.0
go mod tidy
```

## First contract

```go
message := lebro.Message{Role: lebro.RoleUser, Content: "Hello"}
if err := message.Validate(); err != nil { panic(err) }
```

Run a deterministic agent loop—no API key required:

```sh
go run ./examples/agent-loop
```

Next: [[Agents]] for assistants, [[Workflows]] for explicit execution, [[RAG]] for document grounding, or [[HTTP API]] / [[MCP]] to serve your system.

See the [installation guide](https://github.com/tesh254/lebro/blob/main/docs/installation.md) for upgrade guidance.
