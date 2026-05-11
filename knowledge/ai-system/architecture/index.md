---
title: Architecture
domain: ai-system/architecture
summary: The why and shape of the ai-system — multi-agent organization, JIT context loading, MCP egress.
status: draft
updated: 2026-05-10
---

# Architecture

This sub-domain captures the *why* and *shape* of the ai-system: the
high-level organizing principles that explain why the components are
arranged as they are. Concrete entities and formats live under
[`../components/`](../components/index.md) and
[`../mechanisms/`](../mechanisms/index.md) respectively.

## Pages

- [`multi-agent.md`](multi-agent.md) — how agents are organized,
  isolated, and coordinated.
- [`prompt-context-loading.md`](prompt-context-loading.md) — pre-loaded
  vs. loadable vs. discoverable prompts, and the just-in-time manifest
  model.
- [`mcp-egress-boundary.md`](mcp-egress-boundary.md) — MCP as the only
  path out of the system.
