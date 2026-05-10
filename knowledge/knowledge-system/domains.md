---
title: Domains
domain: knowledge-system
summary: What a domain is in this repo, how domains nest, and the top-level domains currently established.
status: stable
updated: 2026-05-10
---

# Domains

A **domain** is a directory under `knowledge/` that groups related concepts.
Domains are the unit of organization in this repository.

## Properties

- A domain has a name (the directory name, kebab-case).
- A domain has an `index.md` acting as its map of content.
- A domain may contain pages (concepts) and sub-domains (sub-groupings).
- Domains nest recursively. There is no fixed depth limit, but see
  [`promotion.md`](promotion.md) — depth should match the actual structure
  of the concepts, not be added speculatively.

## Top-level domains

- [`knowledge-system/`](index.md) — meta-knowledge about the repo itself.
- [`ai-system/`](../ai-system/index.md) — the ai-system project's domain.
- `<project-name>/` — each downstream project gets its own top-level
  domain as it is added.

The split between `knowledge-system/` and `ai-system/` reflects an
ontological boundary: `knowledge-system/` is meta (how to read/write), and
`ai-system/` is object-level (what the system itself is). Project domains
are also object-level, parallel to `ai-system/`.

## Naming

- Directories: kebab-case.
- **Plural** for collections of like things (`components/`, `skills/`,
  `goals/`).
- **Singular** for single-concept sub-trees that happen to span multiple
  pages (`self-review/`, `knowledge-system/`).
