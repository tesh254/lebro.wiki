# Tools and schemas

Tools are named, schema-backed capabilities registered in a `ToolRegistry`. Lebro validates arguments before execution and results before returning them to an agent or remote caller.

```go
registry, err := lebro.NewToolRegistry(lebrojsonschema.NewCompiler())
if err != nil { panic(err) }
if err := registry.Register(weatherTool{}); err != nil { panic(err) }
```

The registry rejects duplicate IDs and invalid schemas. Treat tool names and schemas as contracts: make compatible additions rather than silent breaking changes.

Run [tools-schema](https://github.com/tesh254/lebro/tree/main/examples/tools-schema) and [schema-validation](https://github.com/tesh254/lebro/tree/main/examples/schema-validation). For remote discovery and exposure, see [[MCP]].
