---
title: Store traces in Twilight (Grafana Tempo)
index: 3
status: Accepted
date: 2026-02-19
author: romain.vasseur
technologies: [Grafana Tempo]
elements: [Twilight]
---

## Decision Outcome

Twilight is Grafana Tempo with object storage.

## Context

Trace volumes make a database-backed store costly.

## Decision Drivers

- Cost-effective storage
- Grafana integration
- Scale

## Considered Options

### Option A: Jaeger with Elasticsearch
Duplicates Shadows.

### Option B: Tempo (chosen)
Object storage.

## Decision Rationale

Tempo is cheap and integrates with Watchtower.

## Consequences

Search is trace-id centric; attribute search is limited.
