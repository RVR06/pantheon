---
title: Server-render the Consent Console
index: 8
status: Rejected
date: 2026-06-02
author: romain.vasseur
technologies: [Blazor WebAssembly]
elements: [Consent Console]
---

## Decision Outcome

Consent Console remains a Blazor WebAssembly client.

## Context

A proposal wanted server-rendered pages to simplify security reviews.

## Decision Drivers

- Attack surface
- Offline resilience
- Skills

## Considered Options

### Option A: Blazor Server
Simpler trust boundary, persistent connection.

### Option B: Blazor WebAssembly (chosen)
Static hosting, no circuits.

## Decision Rationale

Static hosting keeps the console available even when the API is degraded.

## Consequences

Larger initial download.
