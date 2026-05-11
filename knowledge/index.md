---
title: Knowledge
domain: knowledge
summary: Root index of the knowledge repository for the ai-system and its projects.
status: stable
updated: 2026-05-10
---

# Knowledge

The knowledge repository captures how this system is conceived, organized,
and operated. It is the source of truth for the ai-system's conceptual model
and the conventions used to maintain that model.

The knowledge tree is composed of **domains** — directories that group
related concepts. Domains nest recursively. Every domain has an `index.md`
acting as its map of content.

## Domains

- [`knowledge-system/`](knowledge-system/index.md) — meta: how this knowledge
  repository itself is organized, formatted, linked, and edited. Read this
  first if you intend to author or significantly navigate knowledge.
- [`ai-system/`](ai-system/index.md) — the ai-system project's domain: its
  components, architecture, lifecycle, mechanisms, skills, and goals.

Project domains (`knowledge/<project-name>/`) appear here as downstream
projects are added. Each is seeded from `ai-system/` and may specialize.

## See also

- [`../AGENTS.md`](../AGENTS.md) — agent entry point for the whole repo.
- [`../README.md`](../README.md) — human-facing project pitch.
