---
title: "Proposal"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

## AgriPulse - A Serverless Platform for Robusta Coffee Market Monitoring, Agro-weather Analytics and Cultivation Advisory on AWS

* Program: First Cloud AI Journey
* Team size: 4 members
* Planned duration: 4 weeks
* Region: Asia Pacific (Singapore), ap-southeast-1
* Architecture: Serverless, event-driven
* Repository: [integration/agripulse](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
* Dashboard: [AgriPulse](https://d2escos1j99vfn.cloudfront.net/)

### 1. Background and Motivation

#### 1.1. Executive Overview

Robusta coffee growers in Vietnam's Central Highlands need market prices, weather updates, and cultivation information. These data are distributed across several sources, making regular collection and comparison inconvenient.

AgriPulse proposes a centralized platform that collects and processes domestic coffee prices, weather information, and curated cultivation knowledge. Regional results are delivered through a web dashboard, and eligible events can generate email notifications. A serverless, event-driven AWS design supports scheduled jobs and variable access patterns without continuously managed servers.

The platform is a proof of concept for information support, not a substitute for farm-level observation or professional agronomic advice.

#### 1.2. Problem and Objectives

* Market monitoring: prices vary by date and region, requiring consistent records, history, and change analysis.
* Weather information: hourly forecasts need to be summarized into useful time windows for cultivation activities.
* Cultivation knowledge: reference material needs to be organized by season and relevant conditions.
* Reliability and automation: missing, outdated, or unavailable source data can affect recommendations, so the pipeline needs validation, failure handling, and monitoring.

The objective is to integrate four automated subsystems on AWS so users can access regional information through a single dashboard. Pay-per-use, infrastructure as code, and event-driven execution support the intended trial scale.

#### 1.3. Features and Use Cases

| Capability | Intended Scope |
| --- | --- |
| Coffee prices | Domestic prices from Chocaphe.vn, history, changes, SMA7, and SMA30 where sufficient valid data exist. |
| Weather | Open-Meteo current, hourly forecast, and historical data, with update-time checks. |
| Analytics | Weather windows, rainfall and ET0 summaries, and source-referenced rule-based cultivation information. |
| Forecast evaluation | Historical forecasts compared against reference data, publishing metrics only when samples are sufficient. |
| Web and notification | Dashboard, HTTP API, briefings, and email notifications for valid configured recipients. |
| Operations | AWS SAM IaC, logging, monitoring, retry, DLQ, cost controls, and cleanup. |

Users select a region to review prices, changes, weather, and cultivation information. Eligible configured events can generate email notifications to valid recipients.

#### 1.4. Success Conditions

* Collect, validate, store, and process data consistently through all four subsystems.
* Display corresponding API information in the dashboard and deliver eligible notifications to valid recipients.
* Provide repeatable deployment, error visibility, and cost and resource controls.
* Deliver source code, architecture diagrams, evidence, and a bilingual reproducible workshop.

#### 1.5. Assumptions and Constraints

* Target users are Central Highlands Robusta growers, with 20 to 50 users and 4 to 10 email recipients as trial assumptions.
* INT uses Singapore, and source availability, usage permissions, and provider quotas constrain data collection.
* Regional information and metrics depend on coverage, sample counts, and freshness, and do not replace farm observations or professional agronomic advice.
* The account-level lab budget target is 10 USD per month.

### 2. Solution Architecture and Technical Plan

#### 2.1. System Architecture

Four SAM stacks separate operational responsibilities and integrate through data or event interfaces and configuration. DEV supports independent development, while INT uses Singapore.

| Subsystem | SAM template | Main responsibilities |
| --- | --- | --- |
| Data Collection & Storage | data-collection/template.yaml | Scheduled Lambda acquisition, normalization, and DynamoDB SourceData storage. |
| Analytics | analytics/template.yaml | DynamoDB Streams and scheduled Lambda analysis, Configuration and RegionalInsights storage, notification requests to SQS. |
| Web & API | web-api/infrastructure/template.yaml | HTTP API, read Lambda, and static frontend via S3 and CloudFront. |
| Notification | notification/template.yaml | SQS, DLQ, notification Lambda, Notifications table, and Amazon SES. |

Source data to dashboard: price and weather sources -> scheduled collector Lambda -> DynamoDB SourceData -> Streams and Analytics Lambda -> RegionalInsights. Streams on SourceData and Configuration trigger analysis for relevant changes; EventBridge Scheduler also invokes periodic analytics. The user loads the frontend via CloudFront using a private S3 origin and OAC. The browser calls the API Gateway HTTP API directly; Backend API Lambda reads Configuration and RegionalInsights and returns precomputed results. CloudFront is not the API origin in this design.

Eligible event to email: Analytics identifies an eligible notification event and records the result and processing state under the outbox design -> SQS Notification Queue -> Notification Lambda checks recipient eligibility, state, version, and duplicates -> Amazon SES -> the configured farmer or farming household email inbox. SES acceptance does not establish confirmed inbox delivery. Retry, DLQ, and recovery mechanisms improve reliability and limit duplicate sends.

![AgriPulse Overall Architecture on AWS](/images/architecture/AgriPulse.png "AgriPulse Overall Architecture on AWS")

#### 2.2. AWS Service Selection

| AWS Service | Rationale |
| --- | --- |
| AWS Lambda | Event-driven and scheduled compute without continuous server maintenance. |
| Amazon EventBridge Scheduler | Periodic data collection, analytics, and briefing execution. |
| Amazon DynamoDB and Streams | Key-based data retrieval and change-triggered processing for source and configuration data. |
| Amazon SQS and DLQ | Decouple analysis from email processing and isolate failures under a redrive policy. |
| Amazon API Gateway | Expose HTTP endpoints backed by Lambda data retrieval. |
| Amazon S3 and CloudFront | Store and distribute static frontend over HTTPS using a private bucket and Origin Access Control. |
| Amazon SES | Send mail to eligible recipients. |
| AWS IAM | Limit permissions according to subsystem responsibilities. |
| Amazon CloudWatch | Operational logs, metrics, and alarms across the pipeline. |
| AWS SAM and CloudFormation | Repeatable infrastructure deployment and stack-based cleanup. |
| AWS Budgets and Amazon SNS | Billing and operational alerts if the respective resources are enabled and configured. |

The architecture intentionally avoids the following services because they do not fit the system's workload and actual scope:

* Amazon EC2: Collection runs on schedules and analytics runs on events with light traffic, so pay-per-execution AWS Lambda avoids paying for idle always-on servers and OS maintenance.
* Amazon RDS: Coffee prices, weather records, configurations, and precomputed insights are queried by PK/SK keys and tied directly to DynamoDB Streams, making DynamoDB On-demand a better fit without fixed relational database instance costs.
* Dedicated VPC and NAT Gateway: Lambda functions only call public HTTPS data APIs and managed AWS services via IAM without accessing private network resources, avoiding hourly NAT Gateway charges.
* Amazon Bedrock: Cultivation advice is generated deterministically by a Rule Engine using weather thresholds and reviewed agronomic rules, keeping outputs predictable without model inference costs.
* AWS IoT: Weather data is gathered from public regional APIs at pilot scale rather than from physical field sensors.

#### 2.3. Implementation Approach

AWS SAM defines separate stacks for the four subsystems. Members develop in parallel on DEV with agreed contracts and fixtures, then integrate using actual outputs and parameters in INT. Source and configuration are versioned in GitHub, and each subsystem is validated before running both end-to-end flows.

#### 2.4. Security, Reliability and Monitoring

| Area | Design Intent |
| --- | --- |
| Access | Least-privilege IAM, no hard-coded credentials, and no sensitive log content. |
| Infrastructure and data | HTTPS, private S3 with OAC, and service-level encryption at rest. |
| Reliability | Bounded retries, idempotency, outbox and DLQ controls, plus checks for stale data, duplicate messages, and source failures. |
| Observability | CloudWatch Logs, Metrics, and Alarms for the pipeline and queues. |
| Performance and cost | Precomputed results, event-driven Lambda, usage monitoring, right-sizing, and cleanup. |

These choices support five areas of the AWS Well-Architected Framework: Operational Excellence, Security, Reliability, Performance Efficiency, and Cost Optimization.

### 3. Activities and Deliverables

#### 3.1. Four-Week Plan

| Phase | Main Activities | Expected Deliverables |
| --- | --- | --- |
| Week 1 - Discovery and design | Review sources, requirements, and workflows, agree on Data Contract, architecture, IAM, roles, and fixtures. | Proposal, preliminary diagram, contract, and project plan. |
| Week 2 - Development and DEV | Build four subsystems in parallel, create SAM templates, deploy independently, test, and share integration parameters. | Four DEV subsystems, sample data, and integration instructions. |
| Week 3 - INT integration | Deploy in dependency order, connect source-to-dashboard and event-to-email flows, validate errors, schedules, and freshness. | Integration branch, INT dashboard, and integration test records. |
| Week 4 - Testing and completion | E2E, IAM, retry/DLQ, performance, and cost validation, complete diagram, Calculator, bilingual workshop, demo, and cleanup after review. | Evidence pack, workshop, estimate, and completed product. |

#### 3.2. Out of Scope

* ML price or yield forecasts, GenAI or Bedrock, IoT, financial management, and pest diagnosis.
* Precise irrigation or soil moisture measurement, or replacement of agronomic advice.
* Cognito or public email self-registration.
* Large-scale production infrastructure or SLA commitments, as INT serves trial and assessment.

#### 3.3. Path to Trial Operation

1. Finalize the Data Contract and DEV infrastructure.
2. Deploy Notification Base and Data Collection, then hand outputs and parameters to Analytics.
3. Integrate Analytics, Web/API, and Notification Worker while respecting cross-stack dependencies.
4. Enable schedules and notifications in a controlled manner, then validate E2E and monitoring.
5. Publish the demo dashboard and preserve evidence before cleaning unused resources.

### 4. AWS Cost Breakdown

**Estimate scope and evidence.** The AWS Pricing Calculator workload estimate `AgriPulse-CostEstimation` covers a 30-day INT scenario in Asia Pacific (Singapore), `ap-southeast-1` (CloudFront uses Asia-Pacific edge pricing). The exported file `AgriPulse_Cost_Estimation.csv`, dated 20 December 2026 at 22:02 (UTC+7), contains 20 usage lines, status `VALID`, and rate type `BEFORE_DISCOUNTS`. Its total is **$10.00/month** (unrounded: $10.00228627). The export is the primary evidence for this estimate, not an AWS invoice.

The workload assumes 1,440 current-weather, 240 forecast, 120 coffee-price, 60 historical/verification, 2,880 analytics tick and 30 daily digest invocations (4,770 scheduled invocations, if enabled). Analytics assumes 9,480 additional stream-triggered invocations. The Lambda request assumptions are 1,860 for Data Collector, 12,390 for Analysis Engine, 50,000 for Backend API and 1,500 for Notification Worker. The Calculator aggregates these into 65,750 requests and 25,478.125 GB-s; these are estimates, not measured execution statistics. The export matches the trial workload target of 50,000 HTTP API requests and 1,000 recipient deliveries per month.

| AWS service | Assumed monthly usage | Calculator export (USD) |
| --- | --- | ---: |
| Amazon EventBridge Scheduler | 4,770 scheduled invocations | 0.0000 |
| AWS Lambda | 65,750 requests; 25,478.125 GB-s (x86) | 0.4378 |
| Amazon DynamoDB | 1.2M RRU; 200,000 WRU; 1 GB-month Standard storage | 0.3130 |
| Amazon API Gateway (HTTP API) | 50,000 requests | 0.0625 |
| Amazon SQS | 300,000 metered requests, including polling, retries and DLQ | 0.1200 |
| Amazon S3 | 1 GB-month; 1,000 PUT-class; 10,000 GET-class requests | 0.0340 |
| Amazon CloudFront | 100,000 HTTPS requests; 5 GB outbound (Asia-Pacific pricing location) | 0.7200 |
| Amazon SES | 1,000 recipient deliveries | 0.1000 |
| Amazon CloudWatch | 20 custom metrics for a full month; 15 standard alarm metrics; 1 GB log ingestion; 0.5 GB-month log storage | 8.2150 |
| Amazon SNS | 100 requests; 100 email delivery attempts (operational alerts, if configured) | 0.0000 |
| **Total for listed items** | | **10.00** |

**Planning reserve.** The exported Calculator total is $10.00228627 (approximately **$10.00/month**). Separately, a planning reserve of $0.12 for 1 GB of direct HTTP API outbound data transfer, not present in the CSV, produces an adjusted planning total of **$10.12/month**. This transfer reserve is a calculation based on a stated assumption, not part of the Calculator export. The actual SES plan and applicable transfer allowances must be checked in the AWS account.

**Pricing details and exclusions.** CloudWatch is the main cost driver ($8.215/month: metrics $6.00, alarms $1.50, log ingestion $0.70, log storage $0.015), followed by CloudFront and the other usage-based services. The export includes $0.12 in SQS requests and $0.72 in CloudFront requests/transfer; DynamoDB's 1 GB storage line, Scheduler and SNS have $0 charges in this export. These are Calculator results at the selected inputs, not a guarantee of free usage. No additional promotional credits or general Free Tier discounts are assumed. Standard Lambda event source mappings for DynamoDB Streams incur no separate stream-read charge; Lambda execution is included above. IAM roles/policies and standard SAM/CloudFormation stack usage have no separate charge in this model. AWS Budgets is conditional on account configuration; no paid Budget Actions are modeled. DEV, other account resources, taxes, exceptional retries and additional paid backup/monitoring services are excluded.

**Actual cost.** No isolated AWS Billing or Cost Explorer report for AgriPulse INT is available in the project evidence used for this estimate. The historical cost of zero in the Calculator export is not proof that the deployed system incurred zero cost. Actual cost is therefore not yet verified and should be reconciled against project-attributable usage and a defined billing period.

**Cost optimization.** Prefer event-driven Lambda, on-demand DynamoDB, precomputed insights, CloudFront caching and SQS retry/idempotency controls. Review actual custom metric dimensions, alarm count and log retention first; ten additional full-month custom metrics would increase the estimate by approximately $3 at the exported rate. Keep the $10/month account budget as a monitoring target, not a spending cap: the exported estimate sits at this target and the total with transfer reserve slightly exceeds it before DEV and other charges. Configure alerts at $5, $8 and $10 if AWS Budgets is enabled, then verify actual spend and remove unused resources after assessment.

### 5. Project Team

| Member | Subsystem | Main Responsibilities |
| --- | --- | --- |
| Member 1 | Data Collection & Storage | Acquisition, normalization, DynamoDB SourceData, Scheduler, Data Contract, source monitoring, DEV and INT deployment. |
| Member 2 | Analytics | Analytics, Configuration and RegionalInsights, outputs, events/outbox, and integration. |
| Member 3 | Web & API | HTTP API, backend Lambda, Dashboard, S3 and CloudFront, retrieval validation. |
| Member 4 | Notification | Queue/DLQ, worker, SES, failure and duplicate handling, and cost coordination. |

The four members work independently and coordinate contracts, configuration, and integration tests.

### 6. Resources, Budget and Risks

#### 6.1. Resources and Cost Control

| Resource | Plan |
| --- | --- |
| Team | Four student members over four weeks. |
| Infrastructure | Authorized AWS account, DEV and INT in Singapore, GitHub, SAM CLI, and AWS CLI. |
| Budget | Account target 10 USD/month with alerts at 50%, 80%, and 100%. |
| Controls | Serverless and on-demand billing, avoid redundant requests, TTL and retention review, disable unused DEV, and retain INT through assessment. |

AWS Budgets is recommended or enabled according to account configuration, with alerts at $5, $8 and $10. It is not an automatic spending ceiling. The $10 target applies to the account; the $10.00/month Calculator export and $10.12/month estimate with transfer reserve cover INT only. Review CloudWatch usage, DEV and other charges in Billing/Cost Explorer.

#### 6.2. Risk and Mitigation

| Risk | Mitigation |
| --- | --- |
| Price page or usage terms change | Verify permission, validate records, and use permitted CSV fallback when applicable. |
| Missing or stale weather data | Bounded retries, retain last valid results, display freshness, and limit sensitive advice. |
| Insufficient historical data or farm-level mismatch | Suppress insufficient-sample statistics and disclose representative locations and reanalysis limitations. |
| Integration issues or duplicate events | Stable Data Contract, independent DEV, retry/idempotency tests, outbox, and DLQ controls. |
| Failed or duplicate email | Check recipient eligibility, quota, and send state, distinguishing SES acceptance from inbox receipt. |
| Unsupported cultivation rules | Use reviewed and referenced guidance, avoiding dosage or precise irrigation prescriptions. |
| Excess cost or limited AWS access | Budget alerts, usage measurement, IAM review, and cleanup. |

### 7. Overall Verification

#### 7.1. Verification Criteria

| Criterion | Pass Condition |
| --- | --- |
| Collection | Valid records stored according to the Data Contract with source and update timestamps. |
| Analytics | Data processed into corresponding outputs, ensuring insufficient samples do not yield misleading metrics. |
| Web and API | Valid API responses and corresponding dashboard content. |
| Notification | Eligible events reach valid recipients, with inbox receipt verified beyond SES acceptance. |
| Reliability and security | Verify failures, duplicates, DLQ, logs, permissions, and access control. |
| Workshop | Repeatable deployment, evidence, Pricing Calculator, and cleanup. |

#### 7.2. Verification Process

* Each member tests on DEV and shares templates, configuration, data, or interfaces with the team.
* The team tests on INT against test cases, cross-checking source outputs, API/dashboard content, and actual email receipt.
* Review AWS evidence, logs, IAM, cost estimate, and diagram, fixing defects and retesting failed scenarios.
* Finalize source code, bilingual workshop docs, diagrams, and demo, keeping INT running through evaluation.

### References

1. [AgriPulse integration repository](https://github.com/TrieuHieu842/AWS-AgriPulse/tree/integration/agripulse)
2. [Chocaphe.vn - Domestic Coffee Prices](https://chocaphe.vn/)
3. [Open-Meteo Forecast](https://open-meteo.com/en/docs), [Historical Weather](https://open-meteo.com/en/docs/historical-weather-api), [Previous Runs](https://open-meteo.com/en/docs/previous-runs-api)
4. [WASI - Integrated Crop Management for Robusta Coffee](https://wasi.org.vn/quy-trinh-quan-ly-cay-trong-tong-hop-icm-cho-ca-phe-voi-giai-doan-kinh-doanh/)
5. [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
6. [AWS SAM Developer Guide](https://docs.aws.amazon.com/serverless-application-model/)
7. AWS pricing references (project estimate: AWS Pricing Calculator export `AgriPulse_Cost_Estimation.csv`, 20/12/2026):

- [AWS Pricing Calculator](https://calculator.aws/)
- [AWS Lambda](https://aws.amazon.com/lambda/pricing/), [EventBridge Scheduler](https://aws.amazon.com/eventbridge/pricing/), [API Gateway](https://aws.amazon.com/api-gateway/pricing/)
- [DynamoDB on-demand](https://aws.amazon.com/dynamodb/pricing/on-demand/), [DynamoDB Streams cost considerations](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/CostOptimization_StreamsUsage.html)
- [Amazon SQS](https://aws.amazon.com/sqs/pricing/), [Amazon SNS](https://aws.amazon.com/sns/pricing/), [Amazon SES](https://aws.amazon.com/ses/pricing/)
- [Amazon S3](https://aws.amazon.com/s3/pricing/), [Amazon CloudFront](https://aws.amazon.com/cloudfront/pricing/), [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/pricing/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/)
