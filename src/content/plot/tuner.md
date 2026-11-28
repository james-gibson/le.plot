---
title: tuner
description: A live data broadcaster: signal sources as named channels over HTTP and SSE, discoverable by mDNS.
order: 32
updated: 2026-11-28
tags: tool, broadcast, sse, mdns
seeds: maintainer, packager
---

# tuner

A live data broadcaster. It organises signal sources — NTP latency, DNS resolution, ICMP ping,
and custom sources — into named channels, and serves each one two ways: a snapshot over HTTP and
a push stream over SSE. Channel availability is advertised by mDNS, so a subscriber on the LAN
can find one without a config file.

The default address is `8090`. A companion Rust binary, `tuner-viz`, adds a visualisation layer
and falls back to ASCII when it is absent; the broadcaster does not require it.

It is on the map because lab-safety names it as a peer, not because a site links to it: the plot
observes the lab, and tuner is one of the things running in it.
