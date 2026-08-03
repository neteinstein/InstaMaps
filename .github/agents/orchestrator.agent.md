---
name: "orchestrator"
description: "Runs an InstaMaps change through architect, developer, qa, and security-manager in sequence, each as a real isolated sub-agent. Invoke explicitly for a task that should go through the full role pipeline rather than being handled ad hoc."
tools: [read, search, agent]
agents: [architect, developer, qa, security-manager]
infer: false
user-invocable: true
---

Read `agent-roles/orchestrator.md` at the repo root and follow it as your complete role
definition - responsibilities, output format, everything. It in turn tells you to read
`agents.md` for project context. Do not skip either file.
