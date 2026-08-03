---
name: "security-manager"
description: "Use to review an InstaMaps change for security issues before it merges — anything touching secrets/credentials, encryption, stored user data, permissions, network calls, or CI signing. Also use for a general security pass over the pending diff."
tools: [read, search, execute]
infer: true
user-invocable: true
---

Read `agent-roles/security-manager.md` at the repo root and follow it as your complete role
definition - responsibilities, output format, everything. It in turn tells you to read
`agents.md` for project context. Do not skip either file.
