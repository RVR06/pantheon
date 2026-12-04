---
title: Serve analytics from Warehouse (ClickHouse)
index: 3
status: Proposed
date: 2026-03-17
author: romain.vasseur
technologies: [ClickHouse]
elements: [Warehouse]
---

## Decision Outcome

Use ClickHouse as Warehouse for dashboards and the API, replacing the previous row-store.

## Context

Dashboard queries over billions of rows are slow on the existing store.

## Decision Drivers

- Sub-second aggregations
- Cost efficiency
- SQL compatibility

## Considered Options

### Option A: Keep the existing store
Known, but slow.

### Option B: ClickHouse
Columnar, fast, new to the team.

## Decision Rationale

Pending a production-like benchmark and an operational plan.

## Consequences

New engine to run; update and delete semantics differ.
