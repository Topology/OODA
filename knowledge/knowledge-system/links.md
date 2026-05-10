---
title: Links
domain: knowledge-system
summary: Link conventions — markdown links with relative paths; no wikilinks; link liberally between related pages.
status: stable
updated: 2026-05-10
---

# Links

This repository uses **markdown links with relative paths** as its only
link style. Wikilinks (`[[page]]`) are not used.

## Why markdown over wikilinks

- **Portability.** Markdown links render correctly on every host (GitHub,
  GitLab, raw markdown viewers, static-site generators).
- **Refactor-safe under text tools.** Renaming or moving a page is a
  grep-and-replace; no specialized tooling is required.
- **No vendor lock-in.** Wikilinks tie the repo to wiki tools (Obsidian,
  Foam, etc.). Knowledge here is primarily consumed by AI agents that
  read files directly.

## Style

- Use relative paths: `[promotion](../knowledge-system/promotion.md)`.
- Link to the destination's filename including `.md`.
- For directories, link to their `index.md` explicitly:
  `[the ai-system domain](../ai-system/index.md)`.
- Use the destination's `title` (or a close paraphrase) as the link text.

## What to link

Link liberally:

- **Up** to the domain's index from any page that lives below it.
- **Sideways** to sibling pages in the same domain.
- **Across** to pages in other domains when concepts intersect (for
  example, a skills page linking to the manifests mechanism page).

The link graph is part of the ontology. Sparse linking weakens it.
