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

## Application-owned storage

Use `RuntimeStore` when a cloud control plane already owns its PostgreSQL
schema, migrations, and application models. Implement and advertise only the
capabilities you need: transcripts, working memory, workflow state, schedules,
observability, and optional transactions. Lebro validates required capabilities
before a model, workflow, or schedule runs. `Store` and `RuntimeStore` are
mutually exclusive configuration paths.

```go
agent, err := lebro.NewAgent(lebro.AgentConfig{
    Definition: lebro.AgentDefinition{ID: "support"},
    Model: model,
    RuntimeStore: controlPlaneStore,
})
```

Adapters without `Transactions` use sequential coupled writes in the documented
order: a failed later write does not roll back earlier writes. Transactional
adapters receive transaction-scoped repositories through `InTransaction`.
Run `storetest.RuntimeStoreContractSuite` in the adapter's own tests to verify
capability advertisement, pagination, cancellation, tenant isolation,
conflicts, transaction behavior, and idempotent observability writes.

`PostgresStoreOptions.Schema` isolates the built-in store's tables and
`schema_migrations` ledger within one validated PostgreSQL schema. Empty keeps
the database search path. For a custom RuntimeStore, migrations and
schema-qualified table layout remain application-owned; see
[custom-postgres-runtime-store](https://github.com/tesh254/lebro/tree/main/examples/custom-postgres-runtime-store).

Lebro does not own organizations, users, credentials, agent definitions,
workflow versions, files, deployments, queues, or billing.
