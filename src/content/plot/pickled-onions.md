---
title: pickled-onions
description: Canonical Gherkin scenarios for every tool in the lab — the contract the others are tested against.
order: 33
updated: 2026-11-28
tags: contract, gherkin, seeds, chronicler
seeds: maintainer
---

# pickled-onions

The world-builder's repository, not a service. It holds canonical Gherkin feature scenarios for
each tool in the lab — `seeds/adhd/`, `seeds/ocd-smoke-alarm/`, `seeds/tuner/` and the rest —
written across the four z-axis layers: physical, temporal, relational and epistemic.

Those seeds are the input to isotope canonicalisation, which is why the row exists here: the
contract the other tools are tested against is authored in this repository, and a disagreement
between a seed and its tool is the finding rather than a documentation bug.

It has no port and no deployment. Its product is the Gherkin, and the hashes the isotope
pipeline checks are of exactly that text.
