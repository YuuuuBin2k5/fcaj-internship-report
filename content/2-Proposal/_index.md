---
title: "Proposal"
weight: 2
chapter: false
pre: "<b>2. </b>"
---

# OmniInbox – A Shared Inbox for Customer Support

## Building a messaging interface with AWS serverless services

### 1. Executive Summary

My team proposes OmniInbox for a small online store where two support agents share responsibility for incoming messages. When an agent opens the inbox, they need to see what the customer asked, who is handling the conversation, and which questions still need a reply.

I am responsible for the **Agent Portal**, where staff manage conversations, and the **Customer Simulator**, which lets the team send test messages from a customer's perspective. I will connect both interfaces to AWS and check that the messages each side sees match the saved conversation history.

The demo will use **Telegram** as the live channel and simulate **Shopee, Zalo, and WebChat**. The Portal will label every conversation created through the Simulator as *Simulated*.

### 2. Problem Statement

### What’s the Problem?

Suppose a customer asks whether a shirt is available in size M. One agent goes to check the stock. A second agent starts their shift, sees the unanswered message, and goes to check the same item. Both can see the question, but neither knows what the other is doing. A follow-up message could easily get lost during the handover.

### The Solution

I propose showing the assigned agent and conversation status next to the reply box. Agents can filter unassigned conversations, claim one, reply, and mark it as resolved. If two agents try to claim the same conversation at once, only one claim succeeds. The other agent sees who took the conversation and keeps their draft.

### Benefits and Return on Investment

A shared inbox could reduce the time agents spend checking with each other and help prevent duplicate replies. To assess the benefit, I will ask two agents to handle the same set of questions using their usual process and then OmniInbox. I will compare the time to first reply, the number of missed questions, and the number of duplicate replies. Once the store knows how many hours it saves and the hourly cost of staff time, it can compare those savings with the monthly operating cost.

### 3. Solution Architecture

The team chose **Asia Pacific (Sydney), `ap-southeast-2`**, for regional resources. Amazon CloudFront and the associated AWS WAF web ACL operate globally. With two agents working in shifts, we can use Lambda to handle requests as they arrive and SQS to absorb bursts of incoming messages.

![OmniInbox architecture showing the path from messaging channels through AWS to the Agent Portal]({{< asset "images/2-Proposal/omniinbox-architecture.png" >}})

*Figure 1. System architecture by the OmniInbox team. [View the full-size diagram]({{< asset "images/2-Proposal/omniinbox-architecture.png" >}}).*

### AWS Services Used

- **Amazon S3, Amazon CloudFront, and AWS WAF** serve the web application from a private bucket using Origin Access Control (OAC). WAF filters requests at CloudFront. CloudFront forwards REST and webhook requests to API Gateway with caching disabled for both routes.
- **Amazon Cognito** authenticates agents. **AWS IAM** limits each Lambda function to the permissions it needs. **AWS Systems Manager Parameter Store** keeps bot credentials out of the web application.
- **Amazon API Gateway and AWS Lambda** handle conversation assignments, history requests, and replies. The WebSocket API delivers new messages while agents have the Portal open.
- **Amazon SQS** separates message intake from processing. **Amazon DynamoDB** stores messages, conversation status, and the assigned agent so the next shift can pick up where the previous one left off.
- **Amazon CloudWatch and Amazon SNS** help the team track errors and receive alerts. **AWS CloudTrail** records configuration changes for later investigation.

### Component Design

1. **Sign-in.** The Portal authenticates directly with Cognito, then calls the REST API through CloudFront to retrieve history and request a connection ticket. The browser uses that ticket to open a WebSocket directly with API Gateway. The CloudFront web ACL does not cover the direct Cognito and WebSocket connections.
2. **Incoming messages.** Telegram sends a webhook through CloudFront. A Lambda function accepts the request and queues the message in SQS. A worker checks for duplicates, saves the message in DynamoDB, and notifies the Portal over WebSocket. For the three simulated channels, the Simulator submits test messages through the REST API. A `QUEUED` response only tells me that the message entered the queue. I still need to check when it appears in the Portal.
3. **Replies.** The Portal sends the reply text and conversation ID. The backend uses the stored conversation to identify the recipient and channel. I will reopen the history in the Portal and compare it with what arrived in Telegram or the Simulator.

### 4. Technical Implementation

**Implementation Phases**

1. Build both interfaces with React and Vite. Use two browser tabs and simulated data to ask a question, claim the conversation, and send a reply.
2. Agree on message IDs, conversation versions, and delivery states with the team. Check that a reply appears once even when the WebSocket event arrives before the REST response.
3. Configure the Sydney build and connect Cognito, REST, and WebSocket. Work with the team to verify that API requests go through CloudFront and that direct requests to the REST API origin are blocked.
4. Repeat the scenarios with two separate accounts, measure message delivery time, and compare the observations with CloudWatch logs. Record local and AWS results separately and document how to repeat the tests and clean up after the demo.

**Technical Requirements**

- An AWS account with permissions for the assigned deployment tasks, two Cognito test accounts, and a Telegram bot configured by the team.
- Node.js 22, React, Vite, and Playwright for the web application. The backend runs on AWS Lambda using Node.js 22.x on arm64.
- The web application needs the CloudFront URL, the WebSocket URL, and the public Cognito configuration. Only the backend may read the bot credentials.

### 5. Timeline & Milestones

**Project Timeline**

| Period | My work | Deliverable |
| --- | --- | --- |
| Weeks 1–7 | Study IAM, networking, servers, and message processing with Lambda, SQS, and DynamoDB. | A walkthrough of the message path and the permissions each component needs. |
| Week 8 | Build the Agent Portal and Customer Simulator with simulated data. | A question and reply exchanged between two browser tabs. |
| Week 9 | Review the architecture, expected traffic, and message tracking with the team. | A list of measurement points from sending a message to displaying it. |
| Weeks 10–11 | Configure the web application for CloudFront, handle assignment conflicts, and synchronize conversation history. | A build and Playwright tests for receiving, replying, and reconnecting. |
| Week 12 | Test on AWS with the team, review costs, and finish the bilingual guide. | A demo, measurements by channel, and resource cleanup instructions. |

### 6. Budget Estimation

The team assumes two agents working eight hours a day for 22 days a month. The **6,000 monthly messages** include 3,000 incoming messages and 3,000 replies. If both agents keep the Portal open for their entire shift, the total WebSocket connection time is **2 × 8 × 22 × 60 = 21,120 minutes per month**.

### Infrastructure Costs

| Item | Monthly assumptions | USD/month |
| --- | --- | ---: |
| Amazon API Gateway | 12,000 REST and webhook requests, 20,000 WebSocket messages, 21,120 connection minutes | 0.08 |
| AWS Lambda | About 19,276 invocations and 905.27 GB-seconds | 0.02 |
| Amazon SQS | Sending, receiving, and deleting messages, including polling an empty queue | 0.26 |
| Amazon DynamoDB | Conversation history and status updates | 0.06 |
| Amazon S3 | Storage and retrieval of web assets for CloudFront | 0.03 |
| Amazon CloudFront | 10,000 web requests, 12,000 REST and webhook requests, 1.12 GB delivered to users | 0.17 |
| Amazon Cognito | 2 agents on the Lite tier | 0.00 |
| AWS WAF | 1 global web ACL, 2 rules, 22,000 requests | 7.01 |
| CloudWatch, SNS, CloudTrail, and Parameter Store | Logs, alerts, change tracking, and configuration storage | 0.85 |
| Data transfer outside CloudFront | 0.18 GB for WebSocket, Telegram, and other direct connections | 0.02 |
| **Total base cost** | **Excludes taxes and optional AI features** | **8.50** |

At this level of usage, the annual estimate is **USD 102**. Optional reply suggestions using Amazon Bedrock would add an estimated USD 0.06 per month. The table uses the team's usage estimates before AWS credits. I will check the assumptions in the [AWS Pricing Calculator](https://calculator.aws/) and compare them with usage in AWS Billing for the demo period.

**Cost Optimization**

AWS WAF accounts for about **82.5%** of the estimated cost. I will work with the team to compare the current estimate with a CloudFront plan that includes WAF, using the same traffic and protection requirements. In the Portal, I will count history requests after WebSocket reconnections and check whether any redundant calls can be removed without missing messages.

The team plans to set a **USD 10 monthly budget** in AWS Budgets with alerts at 80% and 100%. After testing, I will stop the Simulator, close active connections, and review the resources to remove with the team, especially the web ACL and any rules that still incur charges.

### 7. Risk Assessment

#### Risk Matrix

| Risk | Likelihood | Impact |
| --- | --- | --- |
| Two agents try to claim the same conversation | Medium | High |
| A connection drops or a message appears twice | Medium | High |
| Another account sees data from a previous session | Low | High |
| Resources continue to incur charges after testing | Medium | Medium |

#### Mitigation Strategies

- When claiming a conversation, the Portal sends the version the agent is viewing. If the API returns `409 Conflict`, the Portal refreshes the assignment and preserves the draft.
- After reconnecting, the Portal fetches missing history through REST and compares message IDs with those received over WebSocket.
- On sign-out or a `401` response, the Portal closes the connection and clears the previous session's conversation data. I will sign in with a second account in the same browser to check this.
- The team will monitor budget alerts and review the resource list after cleanup.

#### Contingency Plans

If the WebSocket connection stays down, agents can reload a conversation through REST. When delivery is uncertain, the agent should check the message history first. The Portal only offers a retry for a confirmed failure. If Telegram is unavailable during the demo, I will use the Simulator to show the interface and record which Telegram checks still need to be repeated.

### 8. Expected Outcomes

#### Technical Improvements:

- A Telegram message appears exactly once in the Portal. The customer receives the reply in the correct chat, and the history still matches after a refresh.
- When two agents claim the same conversation, only one succeeds. The other agent sees the correct assignment and keeps their draft.
- The Portal recovers messages sent during a disconnection. I will compare individual message IDs because a missing message and a duplicate can leave the total count unchanged.
- The results will distinguish API response time from the time it takes a message to appear on the recipient's screen. For each channel, I will report the sample size, error count, median (p50), and 95th percentile (p95). Messages that never arrive will be listed separately.

#### Long-term Value

When the store connects another live channel, the team can reuse the Simulator scenarios to check incoming messages, shift handovers, and replies to the right customer. For me, the main goal is to be able to trace a message from the moment a customer sends it to the moment an agent sees it, even if the connection drops along the way.
