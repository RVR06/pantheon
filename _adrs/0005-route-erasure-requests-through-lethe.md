---
title: Route erasure requests through Lethe
index: 5
status: Accepted
date: 2026-09-26
author: romain.vasseur
technologies: []
elements: [Lethe, Shredder]
---

## Decision Outcome

Every realm exposes an erasure contract that Shredder in Lethe invokes. Personal data erasure is orchestrated centrally.

## Context

Compliance requires evidence of erasure across all realms.

## Decision Drivers

- Legal compliance
- Auditable evidence
- Consistent process

## Considered Options

### Option A: Each realm handles requests
No central evidence.

### Option B: Lethe orchestrates (chosen)
One audit trail.

## Decision Rationale

A single orchestrator is the only way to produce one proof of erasure.

## Consequences

Every realm owes Lethe a contract; Lethe availability affects compliance deadlines.
