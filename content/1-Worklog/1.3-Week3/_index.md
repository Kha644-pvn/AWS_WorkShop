---
title: "Week 3 Worklog"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

## EventBridge, SQS, and failure handling

**15 Oct 2026–21 Oct 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Distinguish event buses, Scheduler, DynamoDB Streams, and queues in the project architecture.

## Daily activities

| Planned date | Task |
| --- | --- |
| 15 Oct 2026 | Study the EventBridge bus, event pattern, and target for PriceTargetCrossed. |
| 16 Oct 2026 | Study Scheduler and distinguish delivery failures from Lambda asynchronous processing failures. |
| 19 Oct 2026 | Compare SQS Standard and FIFO, including MessageGroupId, visibility timeout, and retention. |
| 20 Oct 2026 | Review how Lambda polls SQS and how redrive handles repeatedly failing messages. |
| 21 Oct 2026 | Draft a matrix of failure sources and replay paths for the Ops and Email DLQs. |

## Expected output

Retry-layer diagram and a recovery matrix for the different failure sources.

## References

- [Amazon EventBridge event buses](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-bus.html)
- [EventBridge Scheduler schedule types](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [Lambda failure handling for DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html)
