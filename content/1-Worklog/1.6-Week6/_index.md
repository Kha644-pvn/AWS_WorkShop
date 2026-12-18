---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

## Integrate EventBridge, Dispatcher, and queues

**05 Nov 2026–11 Nov 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Connect TV1 price alerts to TV4 delivery using the v3.2 event contract.

## Daily activities

| Planned date | Task |
| --- | --- |
| 05 Nov 2026 | Agree on PriceTargetCrossed fields with TV1, including deduplication and correlation IDs. |
| 06 Nov 2026 | Define the custom bus, rule, target invocation permissions, and the delivery failure path. |
| 09 Nov 2026 | Configure SQS FIFO with one MessageGroupId, an Email DLQ, and a redrive policy. |
| 10 Nov 2026 | Implement conditional DeliveryLogs creation and recovery of PENDING records in Dispatcher. |
| 11 Nov 2026 | Test event-to-message flow, enqueue failure, and duplicate events in fixture. |

## Expected output

PriceTargetCrossed contract, bus/rule configuration, queue policy, and reproducible retry cases.

## References

- [Amazon EventBridge event buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [AgriPulse proposal: responsibilities and acceptance](../../2-proposal/index.html)
