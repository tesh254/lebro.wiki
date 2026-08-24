# Agents

Agents are bounded model loops. An `Agent` has a definition, model, optional tool registry and store, and a maximum step count. Only tools named in its definition can run.

```go
agent, err := lebro.NewAgent(lebro.AgentConfig{
	Definition: lebro.AgentDefinition{ID: "assistant", Tools: []lebro.ToolID{"weather.lookup"}},
	Model: model, Tools: registry, MaxSteps: 4,
})
if err != nil { panic(err) }
result, err := agent.Run(ctx, lebro.RunInput{Messages: []lebro.Message{{Role: lebro.RoleUser, Content: "Weather in Nairobi?"}}})
```

Combine agents with [[Tools and schemas]], [[Memory and storage]], strict output schemas, request-level instruction/model resolvers, and [[Workflows|agent/workflow steps]]. Keep allow-lists, tenant context, thread IDs, and limits code-owned.

Run [agent-loop](https://github.com/tesh254/lebro/tree/main/examples/agent-loop), [structured-output](https://github.com/tesh254/lebro/tree/main/examples/structured-output), or [request-resolvers](https://github.com/tesh254/lebro/tree/main/examples/request-resolvers).
