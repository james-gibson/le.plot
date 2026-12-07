---
title: "@lemon/extract"
description: A CLI that reads a TypeScript monorepo's tsconfigs and reports what each one includes.
order: 16
updated: 2026-12-07
tags: package, typescript
seeds: grower
---

# @lemon/extract

A published npm package (`@lemon/extract@0.2.11`) for one problem: a monorepo with hundreds of
`tsconfig` files is slow to start, and some of them are misconfigured in ways that only show up as
a cold-start delay or an out-of-memory failure in CI.

Run it in a repository:

```sh
npx @lemon/extract
```

## What the published tool does

- identifies every unique `tsconfig` naming convention and counts how many files use each;
- counts and summarises the files a particular `tsconfig` includes.

That is the whole of 0.2.11. It assumes `tsc` is available globally, and it reads configs rather
than changing them — the report is the product.

## The README split

The repository now states the split explicitly. The published npm package is `0.2.11`, last
published on 2021-10-01 with its latest registry modification on 2022-04-06. The source checkout is
`0.3.0` and is not published; it adds a read-only GitHub viewer and a read-only MCP surface. The
self-configuring plan — deployment scans, dependency floors, pull requests and repair — lives in
[`docs/plan.md`](https://github.com/gibsunas/lemon-extract/blob/main/docs/plan.md) and is not
shipped.

The row records the package that exists. `npx @lemon/extract` still gets `0.2.11`, which counts
tsconfigs. The newer source and the plan are worth reading, and neither is what the published
command does today.

## What it costs

- **A stale publish.** npm latest is `0.2.11`; the source `0.3.0` with the GitHub viewer and MCP
  surface is not published. `npx` gets the old behaviour, so the published README is the honest one.
- **A split surface.** The source README describes a read-only GitHub viewer and MCP tools; those
  are not available from `npx @lemon/extract`.
- **A global assumption.** It needs `tsc` on `PATH`; in a container that only pins the local
  compiler, it fails before it reports anything.
- **A report, not a repair.** Finding the misconfigured config is the cheap half; deciding which
  project owns the fix is the work it leaves to you.
