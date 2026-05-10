---
title: Ontology
domain: knowledge-system
summary: How ontology is represented in this repo — implicitly, through directory structure, page content, and inter-page links.
status: stable
updated: 2026-05-10
---

# Ontology

The **ontology** of a domain in this repo is not a single document. It is
implicit in three things, taken together:

1. **Directory structure.** A directory groups related concepts.
   Sub-directories group sub-concepts. The shape of a domain's sub-tree is
   itself an ontological statement about how its concepts relate.
2. **Page content.** Each page defines, describes, or specifies one concept.
   The content of a page is the formal statement of that concept.
3. **Links.** Pages link to siblings, parents, and pages in other domains.
   The link graph encodes the relationships between concepts.

There is no `ontology/` directory and no `ontology.json` master schema. An
ontology that lives in a single document tends to drift from the rest of
the repo; an ontology expressed as the *shape of the repo itself* cannot
drift from itself.

## Reading the ontology

To understand the ontology of any domain, read its `index.md` first, then
walk the sub-tree, following links. The `index.md` declares what concepts
belong to the domain and how they are grouped.

## Writing into the ontology

To add a concept, create a page in the appropriate domain. To express a new
relationship, add a link. To establish a new grouping, create a
sub-directory with its own `index.md`. See [`promotion.md`](promotion.md)
for when to promote a flat page into a sub-directory.
