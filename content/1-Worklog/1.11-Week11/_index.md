---
title: "Week 11 Worklog"
date: 2024-01-01
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

## Integration acceptance and stack reproducibility

**10 Dec 2026–16 Dec 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Cross-review TV2's subsystem and have another participant reproduce the stack using the Lab Guide.

## Daily activities

| Planned date | Task |
| --- | --- |
| 10 Dec 2026 | Cross-check TV2's Cognito, profile, and cooperative-boundary flows. |
| 11 Dec 2026 | Repeat fixture smoke tests from price import to email and validate the expected no-send cases. |
| 14 Dec 2026 | Hand over SAM, parameter, SES verification, and CloudWatch/SNS instructions to a teammate. |
| 15 Dec 2026 | Observe a clean-stack rebuild and record its duration, problems, and steps that need rework. |
| 16 Dec 2026 | Update the acceptance checklist and guide and record the deployment version used for rollback. |

## Expected output

TV2 cross-review notes, rebuild evidence, Lab Guide, and rollback checklist.

## References

- [Getting started with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)
- [JWT authorizers for API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [Amazon CloudWatch alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/CloudWatch_Alarms.html)
- [AgriPulse proposal: responsibilities and acceptance](../../2-proposal/index.html)
