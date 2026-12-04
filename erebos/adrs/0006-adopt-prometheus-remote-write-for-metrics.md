---
title: Adopt Prometheus remote-write for metrics
index: 6
status: Proposed
date: 2026-08-12
author: romain.vasseur
technologies: []
elements: [Torch]
---

## Decision Outcome

Add metrics ingestion to Torch and store them in a Mimir-style backend.

## Context

Logs and traces are covered but realm metrics are still ad hoc.

## Decision Drivers

- Complete signal coverage
- Cost
- Grafana integration

## Considered Options

### Option A: Per-realm Prometheus
Fragmented.

### Option B: Central metrics
Unified.

## Decision Rationale

Under evaluation.

## Consequences

Another storage backend to operate.
