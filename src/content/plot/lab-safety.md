---
title: lab-safety
description: The observatory: one safety data sheet per MCP surface, and the pre-flight checks that would enforce them.
order: 34
updated: 2026-11-28
tags: guardrail, sheets, observatory, proposal
seeds: maintainer, packager
---

# lab-safety

The observatory the plot claims to observe: it names the lab's peers and keeps one safety data
sheet per MCP surface, in the 16-section SDS format, written as Gherkin under `sheets/`.

The runtime half is declared and not built. The README lists pre-flight port checks, cluster
invariant checks, experiment gating and teardown auditing as planned responsibilities, so the
row carries `status: proposal`: the register and the sheets exist, the checks that would refuse
an undeclared surface do not yet run.

It is admitted under the lab clause because it is named by the register it keeps. Filing it also
removes the circularity the admission page used to describe: the observatory was the last peer
missing from its own map.
