---
title: "Week 8 Worklog"
weight: 8
chapter: false
pre: "<b>1.8. </b>"
---

### Week 8 Objectives:

* Build a local version of both sides of the chat and handle the case where two agents try to act on the same conversation.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 6 | - Built the Agent Portal for viewing, claiming and replying to conversations. Used the Customer Simulator in a second tab to send a test message as a customer.<br>- Added an ownership check before sending and handled `409` when another agent had already claimed the conversation. | 27/11/2026 | 27/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 7 | - Updated the REST and WebSocket clients to trim spaces and trailing slashes from their base URLs. Added tests for both formats.<br>- Documented the settings in the README and added a static check for the AWS SAM template. | 28/11/2026 | 28/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html) |

### Week 8 Achievements:

* I packaged a local demo so the team could send a message as a customer and reply as an agent. The two tabs share mock data in the same browser.
* All 18 unit tests in the 27 November handoff passed. The AWS connection still needed a separate check with the team’s configuration.
