---
title: qdrant
description: The vector half of the knowledge surface: semantic search over the vault, one collection per engine.
order: 35
updated: 2026-11-28
tags: tool, index, vectors, mcp
seeds: maintainer, packager
---

# qdrant-kb

The vector half of the knowledge surface. Two MCP tools — `qdrant-kb` over the `kb` collection
and `qdrant-kb-cocoindex` over `kb-cocoindex` — answer semantic questions about the vault, with
one collection per indexing engine so the engines can be compared rather than blended.

Every point carries the document text and a metadata payload that separates public from private
(`public/`, `historical/`, `lore/`, `projects/` against `personal/`), so a query can be scoped
even though the cluster is shared. The cluster is Qdrant Cloud, addressed by credentials in the
agent config; the same pipeline can be pointed at a local instance instead.

It is a row because it indexes the documentation, which is the `docs` clause — not because the
lab owns the engine.
