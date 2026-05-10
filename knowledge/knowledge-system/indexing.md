---
title: Indexing
domain: knowledge-system
summary: The index.md-per-directory pattern — every domain has a map of content; deep content lives in sibling pages.
status: stable
updated: 2026-05-10
---

# Indexing

Every directory under `knowledge/` contains an `index.md` acting as the
**map of content** for that directory. The index orients a reader to the
domain; it does not contain the domain's substantive content.

## Index content

An `index.md` contains, in order:

1. **Frontmatter** — the standard schema (see [`pages.md`](pages.md)).
   The `title` is the human name of the domain; `domain` is the domain
   path.
2. **A short framing paragraph** — one paragraph describing what the
   domain covers and (when relevant) what it does *not* cover.
3. **A child list** — bullets linking to each child page or sub-domain,
   each with a one-line description matched to that child's `summary`
   frontmatter field.
4. **Cross-links** *(optional)* — when the domain depends on or relates
   strongly to other domains, link to those.

## What does not belong in an index

- Deep conceptual content. That lives in sibling pages.
- Implementation details, schemas, or examples. Same.
- Long prose. If an index runs past about half a screen, the framing
  paragraph is probably trying to be a concept page and should split out.

## Why this pattern

A reader (human or agent) navigating the tree should always be able to
land on `<domain>/index.md` and, in under a screen, understand what the
domain is and where to go next. The MOC pattern keeps each navigation
step shallow and predictable.
