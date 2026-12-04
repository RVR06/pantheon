---
title: Persist Loom in PostgreSQL
index: 5
status: Accepted
date: 2026-05-05
author: romain.vasseur
technologies: [PostgreSQL]
elements: [Loom]
---

## Decision Outcome

Loom stores workflow definitions and allocation state in PostgreSQL.

## Context

Relational integrity matters for allocations.

## Decision Drivers

- Transactions
- Known tooling
- Cost

## Considered Options

### Option A: Cosmos DB
Elastic but weaker transactions.

### Option B: PostgreSQL (chosen)
ACID.

## Decision Rationale

Allocation invariants need transactions.

## Consequences

Scaling is vertical first.
