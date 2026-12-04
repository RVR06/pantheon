---
title: Collect telemetry with Torch (OpenTelemetry Collector)
index: 1
status: Accepted
date: 2026-01-10
author: romain.vasseur
technologies: [OpenTelemetry Collector]
elements: [Shadows, Torch, Twilight]
---

## Decision Outcome

Every realm sends OTLP to Torch, the OpenTelemetry Collector, which routes to Shadows and Twilight.

## Context

Each team shipped telemetry differently, making cross-realm correlation impossible.

## Decision Drivers

- One ingestion contract
- Vendor neutrality
- Central sampling

## Considered Options

### Option A: Direct exports
Simple, uncontrolled.

### Option B: Collector (chosen)
Single pipeline.

## Decision Rationale

OTLP plus a collector is the lowest-friction way to unify realms.

## Consequences

Torch is critical infrastructure and must be highly available.
