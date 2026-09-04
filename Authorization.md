# Authorization

Lebro offers tenant-scoped policy hooks; applications authenticate callers and decide which tenant, tools, agents, workflows, threads, and resume operations they may access.

- Resolve tenant identity before creating a run.
- Attach an authenticated persistence boundary with `lebro.WithRuntimeScope`.
  `PolicyStore` checks that a written record's namespace/owner matches this
  verified scope and resolves existing thread, workflow, and schedule scope
  before authorizing derived resources such as messages and snapshots.
- Keep durable IDs and tool allow-lists application-owned.
- Check permission before resume or irreversible action.
- Apply transport limits before model and tool execution.

Run [tenant-policy](https://github.com/tesh254/lebro/tree/main/examples/tenant-policy) and [refund-approval](https://github.com/tesh254/lebro/tree/main/examples/refund-approval) for concrete boundaries.
