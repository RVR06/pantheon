---
title: Publish Dashboards in Grafana
index: 6
status: Accepted
date: 2026-05-12
author: romain.vasseur
technologies: [Grafana]
elements: [Dashboards]
---

## Decision Outcome

Dashboards is a Grafana instance reading Warehouse and Pythia API.

## Context

Business users need self-service charts; building custom UI is wasteful.

## Decision Drivers

- Self-service
- Reuse tooling known in Erebos
- Access control

## Considered Options

### Option A: Custom UI
Full control, high cost.

### Option B: Grafana (chosen)
Rich panels, familiar to ops.

## Decision Rationale

Aligns with the observability stack so skills carry over.

## Consequences

Heavy analytical dashboards need data modelling discipline.
