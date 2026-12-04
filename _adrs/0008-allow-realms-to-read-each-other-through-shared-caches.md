---
title: Allow realms to read each other through shared caches
index: 8
status: Rejected
date: 2026-09-29
author: romain.vasseur
technologies: []
elements: [Ambrosia]
---

## Decision Outcome

Do not allow a realm to read another realm cache such as Ambrosia directly.

## Context

A shortcut was proposed to let Elysium read Olympus plan caches.

## Decision Drivers

- Speed
- Coupling
- Ownership

## Considered Options

### Option A: Direct cache read
Fast, couples internals.

### Option B: Use published APIs (chosen)
Explicit.

## Decision Rationale

Caches are internal; consumers must use the contract.

## Consequences

Slightly higher latency for the occasional cross-realm read.
