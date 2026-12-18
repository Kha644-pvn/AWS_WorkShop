---
title: "Week 9 Worklog"
date: 2024-01-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

## CloudWatch, SNS, and operational runbooks

**26 Nov 2026–02 Dec 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Assign alarm owners and capture evidence from logs through SNS delivery.

## Daily activities

| Planned date | Task |
| --- | --- |
| 26 Nov 2026 | Define correlation-ID JSON logs and exclude email addresses, tokens, and private household data. |
| 27 Nov 2026 | Set alarms for Ops and Email DLQ depth and the oldest message in the delivery queue. |
| 30 Nov 2026 | Set the proposed alarms for EconomicsEngine/AlertEvaluator errors and FAILED/UNKNOWN delivery. |
| 01 Dec 2026 | Connect alarms to SNS, confirm subscriptions, and record owners and first-response actions. |
| 02 Dec 2026 | Run a controlled fixture exercise and retain logs, metrics, ALARM state, and SNS notifications when available. |

## Expected output

Five-alarm inventory, runbooks, and operational evidence traceable by correlation ID.

## References

- [Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html)
- [Amazon SNS email subscribers](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html)
- [AgriPulse proposal: responsibilities and acceptance](../../2-proposal/index.html)
