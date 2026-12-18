---
title: "Week 5 Worklog"
date: 2024-01-01
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

## Bootstrap the AgriPulse SAM stack and IAM

**29 Oct 2026–04 Nov 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Prepare fixture and live environments with scoped permissions for delivery and operations.

## Daily activities

| Planned date | Task |
| --- | --- |
| 29 Oct 2026 | Review TV4 tasks with the team and agree on Singapore and fixture/live stack names. |
| 30 Oct 2026 | Create a SAM skeleton with environment parameters, outputs, tags, and shared resources. |
| 02 Nov 2026 | Map IAM roles to actions and ARNs for Lambda, Scheduler, queues, logs, and SES. |
| 03 Nov 2026 | Review synthetic data, environment configuration, and pre-commit secret checks. |
| 04 Nov 2026 | Run validation and build, then deploy and record a fixture smoke test if AWS access is available. |

## Expected output

SAM skeleton, IAM permissions matrix, fixture/live parameters, and smoke-test evidence when run.

## References

- [Getting started with AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/serverless-getting-started.html)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [AgriPulse proposal: responsibilities and acceptance](../../2-proposal/index.html)
