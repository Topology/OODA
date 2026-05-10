---
title: Mechanisms
domain: ai-system/mechanisms
summary: Cross-cutting machinery and formats — session-notes, skill manifests, context binding, project configuration.
status: draft
updated: 2026-05-10
---

# Mechanisms

This sub-domain captures cross-cutting machinery and file/format
specifications used throughout the ai-system. Mechanisms are not
entities (see [`../components/`](../components/index.md)) and not
architectural principles (see
[`../architecture/`](../architecture/index.md)); they are the concrete
formats and conventions that make the entities and architecture work in
practice.

## Pages

- [`session-notes.md`](session-notes.md) — artifact format and location
  for per-session notes produced by agents.
- [`skill-manifests.md`](skill-manifests.md) — manifest format for
  declaring loadable skills.
- [`context-binding.md`](context-binding.md) — how an agent binds to a
  context and pulls its manifest.
- [`project-configuration.md`](project-configuration.md) — convention
  that project configuration lives in
  `projects/{project-name}/configuration/`, outside `knowledge/`.
