---
title: Run Atropos as an Azure Function
index: 4
status: Accepted
date: 2026-04-17
author: romain.vasseur
technologies: [Azure Function]
elements: [Atropos]
---

## Decision Outcome

Atropos, which terminates workflows, is an Azure Function triggered from Signal Hub.

## Context

Termination is bursty and short-lived.

## Decision Drivers

- Pay per use
- Scale to zero
- Simple deployment

## Considered Options

### Option A: Always-on worker
Idle cost.

### Option B: Azure Function (chosen)
Serverless.

## Decision Rationale

Usage pattern matches consumption pricing.

## Consequences

Cold starts and a different local development story.
