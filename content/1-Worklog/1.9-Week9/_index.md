---
title: "Week 9 Worklog"
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

### Week 9 Objectives:

* Use the local demo to decide what to verify when switching to API Gateway and WebSocket.

### Tasks to be carried out this week:

*Proposed study dates. The actual dates and lab results still need confirmation.*

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Place the two tabs side by side. Record when the customer sends a message, when the API accepts it and when the inbox shows it.<br>- Check what a `QUEUED` response tells us about delivery. | 30/11/2026 |  | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| 4 | - Consider a message arriving while the agent is disconnected. Compare the open thread with the history fetched over REST.<br>- Describe how to spot missing or duplicate messages after reconnecting. | 02/12/2026 |  | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| 6 | - Review the CloudWatch Logs Insights examples. Use a test message ID to plan a search across ingestion, processing and event delivery.<br>- Study how the lab counts application errors and sets an alarm on that count. | 04/12/2026 |  | [Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/)<br>[CloudWatch Alarms](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |

### Week 9 Achievements:

* **Expected outcome** — A checklist for normal delivery, duplicate delivery and disconnection. Each case should compare what the agent sees with the conversation history after a refresh.
