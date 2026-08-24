# Memory and storage

Give an agent a `Store` and caller-owned `RunInput.ThreadID` to persist conversation history. Models never choose durable identity.

```go
result, err := agent.Run(ctx, lebro.RunInput{
	ThreadID: lebro.ThreadID("customer-acme-1"),
	Messages: []lebro.Message{{Role: lebro.RoleUser, Content: question}},
})
```

Use `MemoryStore` for tests, SQLite for file-backed durability, and Postgres for shared production deployment. SQLite/Postgres (and vector variants) expose `Migrate(context.Context)`; migrate before serving traffic.

Run [thread-history](https://github.com/tesh254/lebro/tree/main/examples/thread-history), [storage-sqlite](https://github.com/tesh254/lebro/tree/main/examples/storage-sqlite), or [storage-postgres](https://github.com/tesh254/lebro/tree/main/examples/storage-postgres). Read the [migration guide](https://github.com/tesh254/lebro/blob/main/docs/migrations.md) before altering stored data.
