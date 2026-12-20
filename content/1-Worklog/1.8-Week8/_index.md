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
| Fri | - Built the Agent Portal for viewing, claiming and replying to conversations. Used the Customer Simulator in a second tab to send a test message as a customer.<br>- Added an ownership check before sending and handled `409` when another agent had already claimed the conversation. | 27/11/2026 | 27/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Portal · 07f6a83](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/07f6a83f7c28e733c04db2415e5b67695a8e18bf) |
| Sat | - Updated the REST and WebSocket clients to trim spaces and trailing slashes from their base URLs. Added tests for both formats.<br>- Documented the settings in the README and added a static check for the AWS SAM template. | 28/11/2026 | 28/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html)<br>[WebSocket · 3fb2e6b](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/3fb2e6b926ee7a5326ac779985cffa7d7102f334)<br>[AWS SAM · d49361f](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/d49361fd6d8689303270541f1ba9f5b950a72c4f) |

### Week 8 Achievements:

* I packaged a local demo so the team could send a message as a customer and reply as an agent. The two tabs share mock data in the same browser.
* All 18 unit tests in the 27 November handoff passed. At that point I had only checked the local build with mock data.
