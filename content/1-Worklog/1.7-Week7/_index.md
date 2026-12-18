---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

## Send email through Notifier and SES Sandbox

**12 Nov 2026–18 Nov 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Complete the test delivery path and reconcile DeliveryLogs states.

## Daily activities

| Planned date | Task |
| --- | --- |
| 12 Nov 2026 | Verify the SES identity and consenting test recipients in the correct Region. |
| 13 Nov 2026 | Attach FIFO to Notifier and configure batch size, timeout, visibility timeout, and send pacing. |
| 16 Nov 2026 | Recheck opt-in and freshness and use a conditional write for PENDING to SENDING. |
| 17 Nov 2026 | Record ACCEPTED and the SES MessageId and distinguish temporary errors, FAILED, SKIPPED, and UNKNOWN. |
| 18 Nov 2026 | Test the target-crossing flow with a verified inbox or SES simulator and retain logs and delivery evidence when available. |

## Expected output

SES/Notifier configuration, DeliveryLogs state matrix, and send evidence when run.

## References

- [Amazon SES sandbox and production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html)
- [Amazon SES mailbox simulator](https://docs.aws.amazon.com/ses/latest/dg/send-an-email-from-console.html)
- [Using Lambda with Amazon SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)
- [AgriPulse proposal: responsibilities and acceptance](../../2-proposal/index.html)
