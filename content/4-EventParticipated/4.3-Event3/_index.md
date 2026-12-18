---
title: "Event 3"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.3. </b> "
---

# Cloud Mastery 1

**Event name:** Cloud Mastery 1

**Date and time:** 9:00 on 12 December 2026

**Location:** 26th floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City

**Role:** Attendee

## Event Objectives

The workshop used advanced AWS topics (levels 300–400) to show how operating large, security-sensitive workloads in e-commerce and banking differs from running a lab or a small project.

It introduced key ideas and terminology in CloudOps, DevSecOps, Platform Engineering, Chaos Engineering, multi-account networking, and high availability to help students prepare for technical roles.

## Speakers

Duy Khánh, Phúc Khang, Nguyễn Văn Duy Khiêm, Anh Hiếu

## Key Highlights

### Session 1 – From Secure Code to Safe Release

- The opening session covered CloudOps responsibilities, including cost, infrastructure as code (IaC), IAM, governance with SCPs, AWS Config and mandatory tags, observability, security, and networking.
- Shift-left security (24:25) used Snyk (23:08) to illustrate early checks for source code issues, dependency CVEs and patches, container base image risks, and IaC misconfigurations such as public-read ACLs.
- The deployment comparison (27:02) covered all-at-once, rolling, blue/green, and canary strategies. It discussed rollback speed, the cost of running parallel environments, and a canary example that increased traffic from 1% to 100% in stages.
- Separating deployment from release (32:52) let teams use LaunchDarkly feature flags to enable, disable, or limit a feature to selected users without redeploying.

### Session 2 – Beyond Traditional CloudOps on AWS: Build, Break, Heal

- In the CloudMart example, a team supporting 50 developers, 10 testers, and 20 microservices spent 150 of its 200 weekly CloudOps hours creating environments through tickets.
- Build (49:24): A Backstage-based internal developer platform offered a standard path with a code template, Dockerfile, Terraform, GitHub Actions with OIDC, Amazon ECS on AWS Fargate, Amazon ECR, and IAM and tagging guardrails. The team also discussed per-PR environments (52:58), teardown when a PR closes, and time-based cleanup.
- Break (55:28): The speakers described controlled experiments with AWS Fault Injection Service. They established a steady state and hypothesis, injected a fault within a limited scope, observed the result, and used a CloudWatch-based stop condition.
- Heal (01:01:45): A CloudWatch alarm detects a higher error rate, EventBridge and Step Functions choose a response, Lambda or Systems Manager Automation rolls back the ECS task definition or waits for approval, and metrics verify the result.
- The final part (01:09:44) compared automation, AIOps, and agentic operations. The last approach used logs, metrics, and retrieval from internal runbooks to propose actions under IAM limits, with human approval for risky actions and an audit trail.

### Session 3 – Multi-Account VPC Connectivity and a Banking Use Case

- Separating mobile, payment, fraud, lending, and data workloads into AWS accounts helped isolate failures and meet compliance needs. The session reviewed VPCs, CIDR blocks, subnets, route tables, security groups, and network ACLs, including the five addresses AWS reserves per subnet.
- VPC peering (01:24:33) provides private point-to-point connectivity and is non-transitive. The talk discussed shared NAT and VPN limitations, inter-AZ charges, and the management overhead of maintaining 45 peering connections for 10 full-mesh VPCs.
- Transit Gateway (01:36:00) illustrated a centralized model shared through AWS RAM. Topics included routing segregation, shared egress, hybrid connectivity through VPN or Direct Connect, and a centralized inspection VPC with Gateway Load Balancer. Appliance Mode helped preserve symmetric flows. The presenters used about $541 per month as an estimate in their 10-VPC illustration.

### Session 4 – High Availability in the Enterprise

- The “Sống hay Sập” opening game used four Multi-AZ scenarios to examine shared NAT Gateway dependencies and health checks that cause Auto Scaling to replace healthy instances when a downstream database is unhealthy.
- The session contrasted instance failure, loss of an Availability Zone, and gray failures where health checks still pass while users experience errors.
- The metrics discussion (02:08:08) covered serial and parallel availability, RTO, RPO, SLOs, error budgets, MTBF, and MTTR. Five independent components at 99.9% availability each provide about 99.5% overall if all five must be available.

## Key Takeaways

- I learned to distinguish deployment from release and use feature flags to control rollout risk.
- I saw how to incorporate code, dependency, container, and IaC scans early in development and CI/CD.
- I learned how self-service platforms, chaos experiments, and automated detection, response, and verification fit together, with controls on high-risk operations.
- I learned how to evaluate direct peering for a small number of VPCs and Transit Gateway for more complex multi-account, inspection, egress, or hybrid connectivity needs.
- I learned to account for static stability, hidden dependencies, the data and control planes, and gray failures when evaluating high availability.

## Applying to Work

- Add a scanner such as Snyk to GitHub Actions to flag dependency CVEs and IaC misconfigurations before merging.
- Use blue/green or canary releases with feature flags when a product serves real users and needs a fast rollback.
- Use Terraform to provision isolated environments per pull request and set up time-based cleanup.
- Plan non-overlapping CIDR blocks early and assess whether a multi-account project needs Transit Gateway, centralized egress, and a dedicated inspection VPC.
- Review high-availability assumptions with error-rate alarms, focused ALB health checks, and capacity that can absorb failures without relying on emergency provisioning.

## Event Experience

Cloud Mastery 1 offered a direct look at problems I rarely see in student labs. The FCAJ and industry speakers kept the room engaged with audience questions and practical analogies, including guardrails as railings on a bridge. Anh Hiếu’s “Sống hay Sập” game prompted the audience to debate architecture pitfalls.

The session ran for nearly three hours and covered demanding material, from availability calculations to banking architecture. The speakers encouraged students to take note of unfamiliar concepts and return to them as their careers progressed.

In the closing quiz, more than 100 attendees scanned a QR code and worked through 19 questions together to defeat an in-game boss. The top five received prizes, including AWS caps and stickers.

## Event Photos

![Check-in photo at the Cloud Mastery 1 workshop](../../images/4-EventParticipated/cloud-mastery/check-in.jpg)

![The Build, Break, Heal presentation](../../images/4-EventParticipated/cloud-mastery/build-break-heal.jpg)

![The From Secure Code to Safe Release presentation](../../images/4-EventParticipated/cloud-mastery/secure-code-safe-release.jpg)
