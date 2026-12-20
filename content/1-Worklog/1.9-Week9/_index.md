---
title: "Week 9 Worklog"
weight: 9
chapter: false
pre: "<b>1.9. </b>"
---

### Week 9 Objectives

* Build a local version of both sides of the chat and handle the case where two agents try to act on the same conversation.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Fri | - Built the Agent Portal for viewing, claiming and replying to conversations. Used the Customer Simulator in a second tab to send a test message as a customer.<br>- Added an ownership check before sending and handled `409` when another agent had already claimed the conversation. | 27/11/2026 | 27/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html)<br>[Portal · 07f6a83](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/07f6a83f7c28e733c04db2415e5b67695a8e18bf) |
| Sat | - Updated the REST and WebSocket clients to trim spaces and trailing slashes from their base URLs. Added tests for both formats.<br>- Documented the settings in the README and added a static check for the AWS SAM template. | 28/11/2026 | 28/11/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/sam-specification-template-anatomy.html)<br>[WebSocket · 3fb2e6b](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/3fb2e6b926ee7a5326ac779985cffa7d7102f334)<br>[AWS SAM · d49361f](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/commit/d49361fd6d8689303270541f1ba9f5b950a72c4f) |

### Week 9 Achievements

* I packaged a local demo so the team could send a message as a customer and reply as an agent. The two tabs share mock data in the same browser.
* All 18 unit tests in the 27 November handoff passed. At that point I had only checked the local build with mock data.
* **Reply permissions.** Another tab can change the assignment after an agent opens the inbox. The app needs to check ownership again before sending and tell the agent when a `409` response means someone else has claimed the conversation.
* **Delivery status.** In the [mock tests](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/07f6a83f7c28e733c04db2415e5b67695a8e18bf), an HTTP `200` response can still carry a `FAILED` status. When testing a retry, I need to compare the `messageId` values to tell whether the app updated the original message or created a duplicate.
* **Limits of local testing.** Checking the SAM template can catch missing resource declarations. Verifying that a message actually passed through the queue and reached the Portal required the [Week 12 AWS tests](../1.12-week12/).

#### Optional practice with FCAJ labs

* [Serving the interface](https://000117.awsfcaj.com/2-static-website/2.2-cloudfront/) — Trace a page request through CloudFront to S3 and distinguish it from a request for conversations.
* [API Gateway](https://000117.awsfcaj.com/3-api/3.3-api-gateway/) — Match each interface action to an HTTP method and API resource.
* [Calling the API](https://000117.awsfcaj.com/3-api/3.4-call-api/) — Compare the sample request and response with the data expected from the OmniInbox mock.
* [Persisting messages](https://000117.awsfcaj.com/4-dynamodb/4.3-read-write/) — Trace one message through a write and a read after reloading the page. Choose a field to identify duplicates.
* [API access control](https://000117.awsfcaj.com/6-identity/6.3-authorizer/) — Distinguish access to an authenticated API from permission to reply to another agent’s conversation.
