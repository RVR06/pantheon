---
title: "RabbitMQ"
ring: "trial"
quadrant: "platforms-and-operations"
tags: [messaging]
capability: "message broker"
---

Easy to start with and well understood, so several realms adopted it for their own messaging.

## Context

Pantheon uses RabbitMQ as part of its stack; the ring below reflects what this team has seen in its own context.

## Assessment

Each realm runs its own broker topology. It works, but the overlap with the other brokers is starting to show.

## Recommendation

Keep RabbitMQ in trial while the landscape decides how many brokers it can afford.

## Next Steps

- Compare the brokers in use at the next radar review
