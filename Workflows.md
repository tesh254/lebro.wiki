# Workflows

Use workflows when execution order and state transitions must be explicit. Lebro supports typed linear steps, branches, fan-out/join, map/foreach, bounded loops, sleeps, agent/tool steps, and durable runs.

Steps can suspend with a schema-defined resume contract. The application authorizes the caller that resumes, while Lebro validates resume input before any step runs. Durable schedules create recurring runs.

Learn through [linear](https://github.com/tesh254/lebro/tree/main/examples/workflow-linear), [conditional](https://github.com/tesh254/lebro/tree/main/examples/workflow-conditional-branch), [fan-out/join](https://github.com/tesh254/lebro/tree/main/examples/workflow-fanout-join), [map/foreach](https://github.com/tesh254/lebro/tree/main/examples/workflow-map-foreach), [suspend/resume](https://github.com/tesh254/lebro/tree/main/examples/workflow-suspend-resume), [schedules](https://github.com/tesh254/lebro/tree/main/examples/workflow-schedule), and [agent/tool steps](https://github.com/tesh254/lebro/tree/main/examples/workflow-agents-tools).

For a durable human approval pattern, run [refund-approval](https://github.com/tesh254/lebro/tree/main/examples/refund-approval).

## Scope and durable identity

Set `WorkflowRunInput.Scope` with `RuntimeScope{Namespace, OwnerID}` to carry
an organization and user/service-principal boundary into the durable workflow
record. Schedules and schedule executions preserve the same scope, and list
filters can restrict reads to it. Empty scope remains compatible with
single-tenant applications.

Lebro creates process-independent UUID run IDs by default. A caller may supply
a validated `WorkflowRunInput.RunID` when the control plane needs to correlate
a workflow with its own durable record; an existing workflow run ID is never
silently replaced. `Agent.RunStream` exposes `StreamRun.RunID` immediately.

Durable workflow checkpoints accept the same RuntimeStore sequential fallback
when transactions are unavailable. For sleep/wakeup workflows, configure both
durable workflow state and schedules; distributed scheduler leasing and
background execution remain application responsibilities.
