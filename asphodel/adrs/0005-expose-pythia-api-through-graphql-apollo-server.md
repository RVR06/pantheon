---
title: Expose Pythia API through GraphQL (Apollo Server)
index: 5
status: Accepted
date: 2026-04-08
author: romain.vasseur
technologies: [Apollo Server, DataLoader, Node.js]
elements: [Pythia API]
---

## Decision Outcome

Pythia API is a Node.js Apollo Server exposing curated data with DataLoader batching.

## Context

Consumers need flexible queries without a proliferation of REST endpoints.

## Decision Drivers

- Flexible consumer queries
- Avoid N+1 queries
- Typed schema

## Considered Options

### Option A: REST endpoints
Simple, many endpoints.

### Option B: GraphQL (chosen)
One schema, consumer-shaped queries.

## Decision Rationale

GraphQL with DataLoader keeps database round trips under control.

## Consequences

Query cost control and caching need additional design.
