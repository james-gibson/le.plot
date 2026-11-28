---
title: cocoindex
description: The default indexer behind the vector surface: a memoised pipeline in the same point shape.
order: 36
updated: 2026-11-28
tags: tool, index, pipeline, incremental
seeds: maintainer, packager
---

# cocoindex

The default indexer behind that surface. `cocoindex-sync.sh` dispatches to a CocoIndex pipeline
that memoises `process_file`, so a changed document becomes a point without a rebuild, and a
point is removed when its source stops yielding a file.

It writes the same point shape as the hand-rolled `index_kb.py` — the same chunk boundaries,
point ids and plane helpers, reused rather than reimplemented — into its own collection,
`kb-cocoindex`. That separation is deliberate: the two engines stay comparable, and a client can
tell which one answered.

It depends on `qdrant-kb` because it writes into it. The map draws one edge, from here to the
surface.
