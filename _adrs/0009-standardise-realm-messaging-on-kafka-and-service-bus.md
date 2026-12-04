---
title: Standardise realm messaging on Apache Kafka and Azure Service Bus
index: 9
status: Accepted
date: 2026-11-05
author: romain.vasseur
technologies: [RabbitMQ]
elements: []
supersedes: [6]
---

## Decision Outcome

Realm messaging converges on two brokers: Apache Kafka for streams and Azure Service Bus for commands. RabbitMQ moves to hold: no new adoption, and existing uses migrate when their realm is next reworked. This supersedes ADR 0006.

## Context

ADR 0006 proposed converging on fewer brokers and left the choice open. The board has since reviewed the workloads: streams and event feeds fit Apache Kafka, commands and queues fit Azure Service Bus, and RabbitMQ overlaps with both.

## Decision Drivers

- Operational cost
- Skills overlap
- Fit for each workload

## Considered Options

### Option A: Do nothing
Keeps five brokers running.

### Option B: Kafka for streams, Service Bus for commands (chosen)
Two technologies, each with a clear role.

### Option C: Single broker
Simplest, does not fit every workload.

## Decision Rationale

Two brokers cover the workloads while cutting the operational surface from five to two.

## Consequences

Tartarus Styx and Lethe River migrate away from RabbitMQ when reworked. The radar holds RabbitMQ in the meantime.
