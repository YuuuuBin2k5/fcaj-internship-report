---
title: "Week 11 Worklog"
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

### Week 11 Objectives:

* Investigate lost drafts and duplicate replies when two agents share an inbox. Add a way to measure response times.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Updated the sample configuration for Sydney (`ap-southeast-2`) and two test accounts. Cleared conversation data on logout and HTTP `401`.<br>- Drafted the frontend setup and message flow instructions in Vietnamese and English. | 14/12/2026 | 14/12/2026 | [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) |
| 3 | - Kept the draft reply when the API returned `409` because another agent had claimed the thread.<br>- Checked conversation versions before updates and on responses from REST and WebSocket and covered a late response that could overwrite a newer unread count. | 15/12/2026 | 15/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| 4 | - Fixed a duplicate reply when a WebSocket event arrived before the send response. Wrote Playwright scenarios for message flows MF-01 through MF-11.<br>- Added CSV export and separate p50 and p95 calculations for each operation. | 16/12/2026 | 16/12/2026 | [Playwright](https://playwright.dev/docs/mock)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |

### Week 11 Achievements:

* I could lose a draft if another agent claimed the conversation while I was typing. After the fix, the reply box keeps the draft when the API returns `409`, so I can check who owns the conversation.
* A quick API response can still leave the recipient waiting for a message. I separated the API response time from the time it took the message to appear in the receiving tab.
* On 16 December, all 82 unit tests and 21 Playwright tests with mocked data passed on revision `7eb7bf5`.
