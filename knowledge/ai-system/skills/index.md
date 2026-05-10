---
title: Skills
domain: ai-system/skills
summary: Universal AI skills inherited by all agents — system-level and project-level. Loaded via manifests.
status: draft
updated: 2026-05-10
---

# Skills

A **skill** is an invocable capability an agent can use. Skills declared
in this domain are *universal*: they apply to any agent in the
ai-system, including agents working on downstream projects.
Project-specific skill specializations live under
`knowledge/<project-name>/skills/`.

Skills are loaded into an agent's context via **manifests** — see
[`../mechanisms/skill-manifests.md`](../mechanisms/skill-manifests.md)
for the manifest format and
[`../architecture/prompt-context-loading.md`](../architecture/prompt-context-loading.md)
for the loading model (pre-loaded vs. loadable vs. discoverable).

## Catalog

- [`self-review/`](self-review/index.md) — self-awareness and
  self-improvement; produces session-notes at the end of a session.
- [`edit-knowledge-page.md`](edit-knowledge-page.md) — author or revise
  pages in the knowledge repository following the conventions in
  [`../../knowledge-system/`](../../knowledge-system/index.md).

The catalog grows as new universal skills are added.
