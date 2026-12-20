---
title: "Week 10 Worklog"
weight: 10
chapter: false
pre: "<b>1.10. </b>"
---

### Week 10 Objectives

* Use the local demo to decide what to verify when switching to API Gateway and WebSocket.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | **At the office**<br>Used the two-tab demo as an example to explain how a message would travel through the team’s API.<br>Reviewed what a `QUEUED` response confirms about delivery.<br>*What I learned*<br>To measure delivery time, I need both the time the customer sends the message and the time it appears in the agent’s inbox. | 30/11/2026 | 30/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Tue | **At the office**<br>If a customer sends a message while the agent is offline, where should I look when the agent reconnects?<br>*What I learned that week*<br>WebSocket delivers live updates. I can compare the inbox with the conversation history returned by REST to find any messages missed during the outage. | 01/12/2026 | 01/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| Wed | - Considered how to check for messages that arrived while the agent was offline by comparing the open thread with the history available over REST.<br>- Noted how to spot missing or duplicate messages after reconnecting. | 02/12/2026 | 02/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| Fri | - Reviewed the CloudWatch Logs Insights examples and looked at how to filter log entries by message ID.<br>- Studied how the lab counts application errors and sets an alarm on that count. | 04/12/2026 | 04/12/2026 | [Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/)<br>[CloudWatch Alarms](https://000008.awsfcaj.com/5-cloud-watch-alarm/) |
| Sat | - Took part in the 90-minute Take Ownership challenge. I built the React interface and worked with the teammate handling the API to check the order flow with Playwright. | 05/12/2026 | 05/12/2026 | [AWS re:Invent Watch & Build Party](../../4-eventparticipated/4.3-event3/) |

### Week 10 Achievements

* I learned to distinguish when a customer clicks Send, when the API returns `QUEUED` and when the message appears in the inbox. In OmniInbox, `QUEUED` confirms that the request entered the queue. To verify delivery, I also check the agent’s inbox.
* After WebSocket reconnects, I can compare the message IDs on screen with the history fetched over REST. Checking the total alone could hide a missing message if another one appeared twice.
* The CloudWatch lab showed me how to filter logs by message ID to see where processing stopped. For recurring errors, I can use a metric filter to count occurrences and set an alarm on that count.
