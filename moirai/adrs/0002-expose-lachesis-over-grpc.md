---
title: Expose Lachesis over gRPC
index: 2
status: Accepted
date: 2026-02-24
author: romain.vasseur
technologies: [.NET, gRPC]
elements: [Clotho, Lachesis, Spindle Console]
---

## Decision Outcome

Lachesis, the allocation service, is a .NET gRPC service consumed by Clotho and Spindle Console.

## Context

High-frequency calls and strict contracts between internal services.

## Decision Drivers

- Strict contracts
- Low overhead
- Streaming

## Considered Options

### Option A: REST
Ubiquitous, looser contracts.

### Option B: gRPC (chosen)
Typed, efficient.

## Decision Rationale

Protobuf contracts make breaking changes visible.

## Consequences

Browsers need a gRPC-Web proxy.
