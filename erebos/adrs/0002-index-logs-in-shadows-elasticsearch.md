---
title: Index logs in Shadows (Elasticsearch)
index: 2
status: Accepted
date: 2026-01-25
author: romain.vasseur
technologies: [Elasticsearch]
elements: [Shadows]
---

## Decision Outcome

Shadows stores logs in Elasticsearch with a 30 day hot retention.

## Context

Operators need full-text search over logs during incidents.

## Decision Drivers

- Fast text search
- Retention control
- Familiar tooling

## Considered Options

### Option A: Loki
Cheaper, weaker queries.

### Option B: Elasticsearch (chosen)
Full-text search.

## Decision Rationale

Incident response relies on rich queries.

## Consequences

Storage cost grows with ingestion.
