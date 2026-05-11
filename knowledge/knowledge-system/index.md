---
title: Knowledge System
domain: knowledge-system
summary: Meta-domain describing how the knowledge repository itself is organized and edited.
status: stable
updated: 2026-05-10
---

# Knowledge System

This domain documents the knowledge repository itself — its structure, file
format, link conventions, indexing pattern, and the rules for evolving the
structure over time. It is meta-knowledge: knowledge about how to read and
write knowledge in this repo.

A fresh agent should read this domain before authoring or navigating
elsewhere; the conventions defined here are assumed by every other page.

## Pages

- [`ontology.md`](ontology.md) — how ontology is represented (structure +
  content + links) and why there is no `ontology/` directory.
- [`domains.md`](domains.md) — what a domain is, how domains nest, and how
  top-level domains relate (`knowledge-system`, `ai-system`, project
  domains).
- [`pages.md`](pages.md) — file format: markdown with YAML frontmatter, the
  frontmatter schema, body conventions.
- [`links.md`](links.md) — link conventions: markdown relative links, no
  wikilinks, when and where to link.
- [`indexing.md`](indexing.md) — the `index.md`-per-directory pattern; what
  belongs in an index vs. a sibling page.
- [`promotion.md`](promotion.md) — when a single page becomes a sub-domain,
  and how to perform that promotion cleanly.
