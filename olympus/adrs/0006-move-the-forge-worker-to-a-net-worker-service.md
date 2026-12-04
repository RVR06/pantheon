---
title: Move the Forge Worker to a .NET Worker Service
index: 6
status: Accepted
date: 2026-06-09
author: romain.vasseur
technologies: [.NET Worker Service, Go]
elements: [Forge Worker, Hephaestus CLI]
supersedes: [5]
---

## Decision Outcome

Rewrite the Forge Worker as a .NET Worker Service, superseding ADR-0005. Hephaestus CLI stays in Go.

## Context

Duplicating token validation, telemetry and the Hermes client in Go cost more than the start-up gain.

## Decision Drivers

- Reuse shared .NET libraries
- One telemetry pipeline
- Keep Go where it shines: the CLI

## Considered Options

### Option A: Stay in Go
Requires duplicating shared libraries.

### Option B: .NET Worker Service (chosen)
Reuses everything, hosted-service lifecycle.

## Decision Rationale

Operational consistency outweighs the start-up gain; the Forge Worker is a long-lived service anyway.

## Consequences

Container image is larger; the Go skills remain useful only for Hephaestus CLI.
