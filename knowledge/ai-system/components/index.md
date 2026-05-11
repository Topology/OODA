---
title: Components
domain: ai-system/components
summary: The entities the ai-system is made of — agents, projects, workspaces, harnesses, mcp, plugins.
status: draft
updated: 2026-05-10
---

# Components

This sub-domain enumerates the entities that compose the ai-system. Each
page defines what the entity is, what role it plays, and how it relates
to the others. The goal is shared vocabulary across the rest of the
knowledge tree.

Skills are also entities of the system, but they have their own sub-tree
at [`../skills/`](../skills/index.md) because the skill catalog is large
enough to warrant its own organization.

## Pages

- [`agents.md`](agents.md) — what an agent is in this system.
- [`projects.md`](projects.md) — what a project is; relationship to
  workspaces and configuration.
- [`workspaces.md`](workspaces.md) — runtime project instances; lifecycle
  and isolation.
- [`harnesses.md`](harnesses.md) — vendor/model adapters that host an
  agent runtime.
- [`mcp.md`](mcp.md) — MCP servers and adapters; the system's egress
  boundary.
- [`plugins.md`](plugins.md) — bundled deliverable modules.
