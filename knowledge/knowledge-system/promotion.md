---
title: Promotion
domain: knowledge-system
summary: When and how a single page becomes a sub-domain (a directory with index.md and siblings).
status: stable
updated: 2026-05-10
---

# Promotion

Pages start as single markdown files. Some grow until they should become
**sub-domains** (a directory containing `index.md` plus sibling pages).
This page defines when and how to perform that promotion.

## When to promote

A page should be promoted to a sub-domain when any of these become true:

- **Sub-parts become independently loadable.** When a concept's sub-parts
  could each be loaded into an agent's context independently — for
  example, the components of a multi-step skill — they belong as separate
  files, not headings inside one file.
- **Sub-parts become independently invocable.** Skills with multiple
  invocable sub-skills (e.g., `self-review` containing `self-awareness`
  and `self-improvement`) are sub-domains because each sub-skill has its
  own manifest entry.
- **The page exceeds about one screen with natural sub-divisions.** If
  multiple top-level headings inside one file are themselves substantial,
  promote them to siblings.

The default is *not* to promote. A flat page is cheaper to read, write,
and maintain than a sub-domain. Add depth only when depth is real.

## How to promote

1. Create a directory with the same name as the page (drop `.md`).
2. Move the page's content into `<dir>/index.md`. Update its frontmatter
   if needed (the `domain` value typically lengthens by one segment).
3. Split the substantive sub-parts into sibling pages, each with their
   own frontmatter.
4. Trim the new `index.md` to the [indexing pattern](indexing.md) — a
   framing paragraph plus the child list — moving any leftover content
   into the appropriate sibling.
5. Update inbound links from elsewhere in the repo: the path changes
   from `<dir>.md` to `<dir>/index.md` (or to a specific child).

## Reverse: demotion

A sub-domain that has shrunk back to a single concept can collapse to a
single page. The mechanics are the inverse. Demotion is rare; most
domains accrete content rather than lose it. But it is a legitimate move
when a sub-domain has become structural overhead without justifying its
weight.
