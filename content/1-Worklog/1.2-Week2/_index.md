---
title: "Week 2 Worklog"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

## API, identity, and AgriPulse data

**08 Oct 2026–14 Oct 2026**

Planned schedule. The outputs below are goals for this week.

## Objective

Understand web delivery, sign-in, the ledger, and break-even triggers to identify TV4 integration points.

## Daily activities

| Planned date | Task |
| --- | --- |
| 08 Oct 2026 | Review CloudFront, private S3 origins, and Origin Access Control for the static frontend. |
| 09 Oct 2026 | Read about Cognito and the API Gateway HTTP API JWT authorizer. |
| 12 Oct 2026 | Map AgriPulse public, me, and coop routes and the checks for household and cooperative access. |
| 13 Oct 2026 | Study DynamoDB keys, conditional writes, and transactions involving FarmEvents and CropSeasons. |
| 14 Oct 2026 | Trace CropSeasons Streams through EconomicsEngine and FarmInsights and identify observability points. |

## Expected output

Public/private boundary notes and a map of API flows, input versions, and operational integration points.

## References

- [CloudFront Origin Access Control](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [JWT authorizers for API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-jwt-authorizer.html)
- [DynamoDB transaction APIs](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)
