---
title: "Week 12 Worklog"
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

### Week 12 Objectives

* Check for lost drafts and duplicate messages when two agents work on the same conversation.
* Measure delivery times, test the message flows on AWS and finish the report and demo video.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Mon | - Updated the sample configuration for Sydney (`ap-southeast-2`) and two test accounts. Cleared conversation data on logout and HTTP `401`.<br>- Drafted the frontend setup and message flow instructions in Vietnamese and English. | 14/12/2026 | 14/12/2026 | [Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html)<br>[CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html) |
| Tue | - Kept the draft reply when the API returned `409` because another agent had claimed the thread.<br>- Checked conversation versions before updates and on responses from REST and WebSocket and covered a late response that could overwrite a newer unread count. | 15/12/2026 | 15/12/2026 | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[DynamoDB conditions](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html) |
| Wed | - Fixed a duplicate reply when a WebSocket event arrived before the send response. Wrote Playwright scenarios for message flows MF-01 through MF-11.<br>- Added CSV export and separate p50 and p95 calculations for each operation. | 16/12/2026 | 16/12/2026 | [Playwright](https://playwright.dev/docs/mock)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |
| Thu | - Fixed the Load More button for empty pages that still had a `nextToken`. I also wrote a tool to summarise Playwright results and cross-check the CSV files. | 17/12/2026 | 17/12/2026 | [DynamoDB pagination](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html)<br>[Performance measurements](../../5-workshop/4-testing-demo/4-performance-demo-video/) |
| Fri | - Timed 20 WebChat messages on release #11. Once the team switched to #14, I checked both directions of the Telegram conversation, reloaded the history and ran the remaining cases with prepared test data.<br>- Helped the backend team check WebSocket authorisation. I wrote a test to confirm that when two connections compete for the same ticket, only one succeeds. | 18/12/2026 | 18/12/2026 | [Message flow](../../5-workshop/4-testing-demo/1-message-flow/)<br>[R1810 results](../../5-workshop/4-testing-demo/4-performance-demo-video/)<br>[Backend PR #11](https://github.com/YuuuuBin2k5/fcaj-omniinbox-backend/pull/11) |
| Sat | - Fixed a WebChat warning that mentioned Telegram. I added a channel name check to Playwright and reran two MF-11 cases on #15. I also recorded the Portal and AWS Console steps for our demo. | 19/12/2026 | 19/12/2026 | [Frontend on CloudFront](../../5-workshop/3-manual-deployment/5-frontend/)<br>[MF-11 evidence](../../5-workshop/4-testing-demo/1-message-flow/) |
| Sun | - Recorded the narration and reviewed captions and visuals for all 19 demo scenes. I checked my worklog against Git history, added the shared Proposal and Workshop to my report and checked image paths and CSV links in both languages. | 20/12/2026 | 20/12/2026 | [Proposal](../../2-proposal/)<br>[Workshop](../../5-workshop/) |

### Week 12 Achievements

* **Local tests.** On 16 December, revision `7eb7bf5` passed 82/82 unit tests and 21/21 Playwright tests with mock data. I checked what happened if another agent claimed a conversation while I was typing. When the API returned `409`, I could still read my draft before deciding what to do next.
* **WebChat on AWS.** The Portal received all 20 messages in R1810. The webhook response time was 641.8 ms at p95. From sending a message to receiving its WebSocket event in the Portal, p95 was 1,505 ms. I used to focus on the sender’s tab. This time I opened a separate session to measure when each message reached the recipient.
* **Team acceptance tests.** All 17/17 tests in R1812 passed on #14. While checking the screenshots, I spotted a WebChat warning that mentioned Telegram. Our test covered the retry behaviour but missed the wording. On #15, I reran just the `SENDING` and `UNKNOWN` cases. Both passed (2/2). Each showed the correct channel and neither sent another reply request.
* **Report and demo video.** I reviewed the narration, captions and visuals across all 19 scenes in the [OmniInbox demo](https://www.youtube.com/watch?v=oyU8aZz6aiY). I also checked the screenshot and CSV links in both versions of the report so readers could match the figures to each test run.
