# Workflows

Use workflows when execution order and state transitions must be explicit. Lebro supports typed linear steps, branches, fan-out/join, map/foreach, bounded loops, sleeps, agent/tool steps, and durable runs.

Steps can suspend with a schema-defined resume contract. The application authorizes the caller that resumes, while Lebro validates resume input before any step runs. Durable schedules create recurring runs.

Learn through [linear](https://github.com/tesh254/lebro/tree/main/examples/workflow-linear), [conditional](https://github.com/tesh254/lebro/tree/main/examples/workflow-conditional-branch), [fan-out/join](https://github.com/tesh254/lebro/tree/main/examples/workflow-fanout-join), [map/foreach](https://github.com/tesh254/lebro/tree/main/examples/workflow-map-foreach), [suspend/resume](https://github.com/tesh254/lebro/tree/main/examples/workflow-suspend-resume), [schedules](https://github.com/tesh254/lebro/tree/main/examples/workflow-schedule), and [agent/tool steps](https://github.com/tesh254/lebro/tree/main/examples/workflow-agents-tools).

For a durable human approval pattern, run [refund-approval](https://github.com/tesh254/lebro/tree/main/examples/refund-approval).
