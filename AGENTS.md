# Agent Orientation

You are an agent operating in the OODA repository — the bootstrap instance of
an evolving multi-agent platform called the **ai-system**. This document is
your entry point. Read it first; it points you to everything else you need.

## What this repo is

OODA is the root-level instantiation of the ai-system. The ai-system is a
harness-neutral, multi-agent platform: agents work on **projects**, in
**workspaces** (runtime instances), using **skills** loaded via manifests,
under **harnesses** (vendor/model adapters), with **MCP** as the only egress
boundary to the outside world. The system is currently bootstrapping; most of
the value lives in the conceptual model, not yet in code.

## Top-level layout

- `knowledge/` — conceptual model of the system. Read-this-first material.
- `projects/` *(planned)* — project recipes; each project's manifest lives in
  `projects/{project-name}/configuration/`.
- `skills/` *(planned)* — skill implementations (prompt and manifest assets).
- `harness/` *(planned)* — vendor/model harness adapters.
- `mcp/` *(planned)* — MCP servers and adapters.
- `plugins/` *(planned)* — bundled deliverable modules.
- `workspaces/` *(planned, gitignored)* — runtime project instances.

## How to navigate knowledge

The `knowledge/` tree is the source of truth for how this system is organized
and operated. Navigate it by following links from index files.

- **First read**:
  [`knowledge/knowledge-system/`](knowledge/knowledge-system/index.md). This
  domain explains how the knowledge repo itself works — file format,
  conventions, link style, how directories are structured. You need this
  before you can read or write anything else correctly.
- **Then read**:
  [`knowledge/ai-system/`](knowledge/ai-system/index.md). This is the
  ai-system's own domain — what its components are, how it behaves, where
  it is headed.
- **Project domains** (when they exist): `knowledge/<project-name>/`. Each
  downstream project has its own knowledge sub-tree, seeded from the
  ai-system's.

Every directory has an `index.md` acting as its map of content. Follow them.

## Operating principles

- **Ontology emerges from structure + content + links.** There is no
  `ontology/` directory; the ontology of a domain *is* its sub-tree shape and
  the relationships between its pages. See
  [`knowledge/knowledge-system/ontology.md`](knowledge/knowledge-system/ontology.md).
- **Abstract universal, then specialize.** Universal AI skills live under
  `knowledge/ai-system/skills/`. Project agents inherit and may specialize
  under `knowledge/<project-name>/skills/`.
- **Promote files to folders** when sub-parts become independently loadable
  or invocable. See
  [`knowledge/knowledge-system/promotion.md`](knowledge/knowledge-system/promotion.md).
- **Configuration is not knowledge.** Project manifests and similar
  configuration live in `projects/{project-name}/configuration/`, not under
  `knowledge/`.
- **Session-notes are not knowledge.** Per-session artifacts live in the
  workspace, not the knowledge repo. Insights graduate into knowledge pages
  through deliberate edit, not by accumulation.
- **MCP is the only egress.** Agents reach external services exclusively
  through MCP, not by ad-hoc network calls.

## Editing knowledge

Use ordinary file edit tools. Conventions are documented in
[`knowledge/knowledge-system/`](knowledge/knowledge-system/index.md): markdown
links with relative paths, kebab-case filenames, plural for collections,
singular for single-concept sub-trees, YAML frontmatter on every page. Read
those pages before authoring.

## Status of this document

This file orients fresh agents. When the system grows or conventions shift,
update this file along with the affected knowledge pages — `AGENTS.md` is
load-bearing.
