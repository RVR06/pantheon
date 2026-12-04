---
title: Keep the Kotlin Muses worker on Kafka Streams
index: 4
status: Accepted
date: 2026-04-14
author: romain.vasseur
technologies: [Kafka Streams, Kotlin]
elements: [Muses]
---

## Decision Outcome

Muses is a Kotlin worker built on Kafka Streams for recommendation enrichment.

## Context

Stateful stream processing with exactly-once semantics was required for recommendation scores.

## Decision Drivers

- Exactly-once semantics
- State stores close to compute
- JVM skills available

## Considered Options

### Option A: Apache Spark Structured Streaming
Powerful but heavier.

### Option B: Kafka Streams (chosen)
Library, no cluster.

## Decision Rationale

A library keeps deployment simple and aligns with Harp.

## Consequences

Rebalancing pauses; state recovery needs monitoring.
