---
title: Notify with Signal Hub (Azure Event Grid)
index: 3
status: Accepted
date: 2026-03-30
author: romain.vasseur
technologies: [Azure Event Grid]
elements: [Atropos, Signal Hub]
---

## Decision Outcome

Atropos and other components publish lifecycle events to Signal Hub, an Azure Event Grid topic.

## Context

Many consumers react to workflow completion; point-to-point wiring does not scale.

## Decision Drivers

- Push-based fan-out
- Serverless integration
- Low operation

## Considered Options

### Option A: Service Bus topics
Heavier for notifications.

### Option B: Event Grid (chosen)
Cheap, push-based.

## Decision Rationale

Event Grid fits discrete event notification; durable queues are not needed here.

## Consequences

Delivery is at-least-once without ordering guarantees.
