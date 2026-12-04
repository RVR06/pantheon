---
title: Transform with Reaper (Apache Spark)
index: 2
status: Accepted
date: 2026-01-28
author: romain.vasseur
technologies: [Apache Spark, PySpark, Spark SQL]
elements: [Reaper]
---

## Decision Outcome

Reaper processes Meadow into curated tables using Apache Spark, mostly Spark SQL, with PySpark for custom logic.

## Context

Volumes exceed what a single-node tool handles; analysts prefer SQL.

## Decision Drivers

- Scale-out processing
- SQL-first authoring
- Mature ecosystem

## Considered Options

### Option A: dbt on Warehouse
Simpler, limited for heavy transforms.

### Option B: Spark (chosen)
Scales and supports both SQL and code.

## Decision Rationale

Spark covers both heavy batch jobs and SQL-driven curation.

## Consequences

Cluster tuning skills required; small jobs are over-served.
