# Lebro

Lebro is a Go toolkit for production AI systems: tool-using agents, structured extraction, durable approval workflows, scheduled briefs, agent networks, and MCP or HTTP integrations.

The wiki mirrors Mastra’s documentation journey: begin with installation, learn core primitives, add integrations, then harden and ship.

## Start here

1. [[Get started]] — install Lebro and run a first agent.
2. [[Agents]] — model loops, tools, memory, and structured output.
3. [[Workflows]] — explicit control flow, durable runs, and approval.
4. [[Examples and product builds]] — complete systems to adapt.

## Documentation map

- **Getting started:** [[Get started]], [[Model providers]], [[Examples and product builds]]
- **Core primitives:** [[Agents]], [[Tools and schemas]], [[Memory and storage]], [[RAG]], [[Workflows]], [[Streaming]]
- **Integrations:** [[HTTP API]], [[MCP]], [[Channels and voice]], [[Studio]]
- **Production:** [[Authorization]], [[Observability and evaluations]], [[Operations and releases]]
- **Reference:** [[API reference]], [[Architecture and stability]]

The root `lebro` package is a stable façade; optional packages are added only when the service needs them. Read the [repository README](https://github.com/tesh254/lebro#readme) for the full feature index.
