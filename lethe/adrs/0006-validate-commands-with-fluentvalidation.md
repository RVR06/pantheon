---
title: Validate commands with FluentValidation
index: 6
status: Accepted
date: 2026-05-14
author: romain.vasseur
technologies: [FluentValidation]
elements: [Lethe API, Request Validator]
---

## Decision Outcome

Lethe API validates every command with FluentValidation and Wolverine middleware.

## Context

Validation rules were scattered across controllers.

## Decision Drivers

- Single place for rules
- Testability
- Readable errors

## Considered Options

### Option A: Data annotations
Limited.

### Option B: FluentValidation (chosen)
Composable rules.

## Decision Rationale

Rules become unit-testable code.

## Consequences

One more dependency in the pipeline.
