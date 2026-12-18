---
title: "Week 8 Worklog"
date: 2024-01-01
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

## Failure, deduplication, and recovery tests

**19 Nov 2026–25 Nov 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Verify both DLQs and the conditions for safe recovery.

## Daily activities

| Planned date | Task |
| --- | --- |
| 19 Nov 2026 | Prepare duplicate-trigger and failure-between-PENDING-and-enqueue cases. |
| 20 Nov 2026 | Simulate a Notifier failure to verify Email DLQ redrive and replay preconditions. |
| 23 Nov 2026 | Simulate a worker interruption while SENDING and check UNKNOWN handling and reconciliation before any resend. |
| 24 Nov 2026 | Rehearse an EconomicsEngine failure with TV3, inspect the Ops DLQ, and validate recompute_all recovery. |
| 25 Nov 2026 | Test replay_price with TV1 and verify deduplication and expiry handling. |

## Expected output

Failure matrix and observed outcomes, with separate Ops and Email DLQ runbooks.

## References

- [Lambda failure handling for DynamoDB Streams](https://docs.aws.amazon.com/lambda/latest/dg/services-dynamodb-errors.html)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [AgriPulse proposal: responsibilities and acceptance](../../2-proposal/index.html)
