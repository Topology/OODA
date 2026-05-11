---
title: Pages
domain: knowledge-system
summary: File format for knowledge pages — markdown with YAML frontmatter — and the frontmatter schema.
status: stable
updated: 2026-05-10
---

# Pages

A **page** is a single markdown file in `knowledge/`. Pages express
individual concepts. Every page has YAML frontmatter and a markdown body.

## Frontmatter schema

```yaml
---
title: <human title for the concept>
domain: <domain path, e.g. knowledge-system or ai-system/skills>
summary: <one-line summary, used in parent index listings>
status: draft | stable | stale
updated: <ISO date, YYYY-MM-DD>
---
```

All five fields are required. Additional fields are permitted (tags,
owners, related concepts) but should be added consistently when used.

- `status: draft` — content is incomplete or speculative.
- `status: stable` — content reflects current conventions and the current
  state of the system.
- `status: stale` — content is known to be out of date; needs revision or
  removal.

## Body conventions

- One concept per page. Multiple concepts → multiple pages.
- Open with a brief definition or framing of the concept.
- Use headings sparingly; if a page needs many top-level headings, it is
  probably more than one concept and should split.
- Link liberally to related pages: siblings, parents, and pages in other
  domains. See [`links.md`](links.md).
- Keep pages short. A page that runs past one screen should be evaluated
  against [`promotion.md`](promotion.md) to decide if it should become a
  sub-domain.

## Naming

Page filenames are kebab-case, ending in `.md`. Use the singular form for
the concept (`agent.md`, `workspace.md`) when the page describes a single
concept; use plural when the page describes a *category* of things
(`agents.md` describing what agents are as a class).
