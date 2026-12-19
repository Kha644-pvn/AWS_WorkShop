---
title: "Event 1"
date: 2026-11-14
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Cloud Mastery

**Event Name:** Cloud Mastery

**Date & Time:** 9:00 on 14 November 2026

**Location:** 26th Floor, Bitexco Tower, 02 Hai Trieu Street, Saigon Ward, Ho Chi Minh City

**Role:** Attendee

[View the 3 event photos](#event-photos)

## Event Objectives

The workshop helped me understand what changes when an AI agent moves from a prototype into production. It connected the AWS execution environment with decisions about access, model inputs, and how to follow a request through the system.

## Speakers

Phúc Khang, Duy Khánh, and several other guest speakers.

## Key Highlights

- Running an agent. AgentCore Runtime provides an environment that scales, isolates sessions in microVMs, and supports long-running work and Agent-to-Agent (A2A) communication. AgentCore Memory keeps information needed during a session and can save useful facts, preferences, and summaries for later sessions.
- Following permissions from the user to the tool. AgentCore Gateway exposes existing APIs, AWS Lambda functions, and MCP servers as tools. The session distinguished authenticating incoming requests at the gateway from using AgentCore Identity to obtain credentials for downstream calls. Each tool call needs to stay within the permissions of the current user and the target service.
- Preparing context for a request. The agent can draw on current session information, long-term memory, and passages retrieved from Knowledge Bases. Selecting the relevant material helps keep the answer focused and reduces latency and token use.
- Orchestrating with Strands. The speakers showed how to structure the loop between the model and its tools, set conditions on tool calls, handle errors, and pause for human review when needed.
- Following a request in production. AgentCore Observability collects traces, logs, and metrics. With OpenTelemetry, Amazon CloudWatch, and AWS X-Ray, operators can follow a request to see which tools ran, which step was slow, and where a failure occurred.

## Lessons Learned

- I can keep an agent’s business logic separate from operational responsibilities such as session execution, memory, and troubleshooting.
- I need to give each user the minimum permissions required and enforce them at the gateway, identity layer, and target service. JWT and OAuth support authentication and authorization in that flow.
- I can keep session state and longer-term summaries separately, require human approval for sensitive actions, and use traces to diagnose failures across multiple steps.

## Applying the Learning

For the FCAJ Hackathon System, I propose starting with one AI workflow. The team could first define which roles may call each tool and which data those roles may see. From there, we could limit the context to what the request needs and trace the workflow to distinguish failures in retrieval, model calls, and tool execution. This is a direction for future work on the project.

## Event Photos

![An AWS architecture diagram presented at the workshop](../../images/4-EventParticipated/cloud-mastery-event-1/aws-architecture.jpg)

![The presentation on authorization in AgentCore Gateway](../../images/4-EventParticipated/cloud-mastery-event-1/agentcore-gateway.jpg)

![Check-in photo from the Cloud Mastery event](../../images/4-EventParticipated/cloud-mastery-event-1/check-in.jpg)
