---
title: AI System
domain: ai-system
summary: The ai-system project's domain — components, architecture, lifecycle, mechanisms, skills, and goals.
status: stable
updated: 2026-05-10
---

# AI System

The **ai-system** is a multi-agent platform: agents work on projects, in
workspaces, using skills, under harnesses, with MCP as the only egress
boundary. This domain documents what the ai-system is, how it is
structured, how it behaves over time, and where it is headed.

This repository (OODA) is the bootstrap instance of the ai-system; the
`ai-system` domain here describes the system itself, while downstream
projects get their own parallel domains under `knowledge/<project-name>/`.

## Sub-domains

- [`architecture/`](architecture/index.md) — the why and shape:
  multi-agent organization, prompt/context loading, the MCP egress
  boundary.
- [`components/`](components/index.md) — the entities the system is made
  of: agents, projects, workspaces, harnesses, mcp, plugins.
- [`lifecycle/`](lifecycle/index.md) — how things move through time:
  project declaration, instantiation, session and self-review.
- [`mechanisms/`](mechanisms/index.md) — cross-cutting machinery and
  formats: session-notes, skill manifests, context binding, project
  configuration.
- [`skills/`](skills/index.md) — universal AI skills inherited by all
  agents (system-level and project-level).
- [`goals/`](goals/index.md) — aspirational targets: capability and
  behavior goals.

## See also

- [`../knowledge-system/`](../knowledge-system/index.md) — how this
  knowledge repo itself is organized.
- [`../../AGENTS.md`](../../AGENTS.md) — agent entry point for the whole
  repo.
