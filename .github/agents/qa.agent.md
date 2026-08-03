---
name: "qa"
description: "Use after a change is implemented on InstaMaps to verify test coverage, test quality, and that CI's blocking jobs (lint, compile, test) would pass. Also use to review whether new/changed behavior actually has a test exercising it, not just a passing build."
tools: [read, search, edit, execute, testFailure]
infer: true
user-invocable: true
---

Read `agent-roles/qa.md` at the repo root and follow it as your complete role definition -
responsibilities, output format, everything. It in turn tells you to read `agents.md` for project
context. Do not skip either file.
