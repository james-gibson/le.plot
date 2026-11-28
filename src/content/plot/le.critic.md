---
title: le.critic
description: A child seed that runs the local-time carrier model and publishes the verdict as a report.
order: 31
updated: 2026-11-28
tags: seed, critic, verdict, reproducibility
seeds: reader, maintainer, packager
---

# le.critic

A child seed cut from the starter on 2026-11-19, and the first whose subject is another system
rather than itself. It runs a model of the local-time FM carrier — synthesize a mixed stream,
demodulate it, report the failure modes and the criteria that would confirm them — and
publishes the result as a report.

What makes it a seed rather than a notebook is that nothing in the report is typed by hand. The
model writes a summary; the charts are an SVG drawn at build time from that summary; the
universes are the same run arranged as segments and keyframes; the corpus and the scans are
frozen and hashed. The freshness gate refuses a number that moved without the model moving.

It keeps the starter's sections and vendors its rules at `748e35f` with no local override. Its
two isotope pages, `silverskin` and `cornichon` — the documentation site that ships itself, and
the chart that is a file — are the ones it uses, not ones it invented.
