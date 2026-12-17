---
title: "Week 12 Worklog"
weight: 12
chapter: false
pre: "<b>1.12. </b>"
---

### Week 12 Objectives:

* Verify the message flow with the team in Sydney, summarise the measurements and finish the instructions for running the frontend.

### Tasks to be carried out this week:

*Planned for 21–25 December 2026.*

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Match the frontend on CloudFront to the Lambda versions in use. Sign in through two independent browser sessions and check which agent can claim a conversation.<br>- Record the error and steps to reproduce it if either session is rejected. | 21/12/2026 |  | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)<br>[Cognito JWT](https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-with-identity-providers.html) |
| 3 | - Send a test message from the simulator, observe the WebSocket event and refresh the page to check the saved history. Check Telegram separately if the bot is ready.<br>- Compare send and receive times by channel and record any messages still missing at the receiving end. | 22/12/2026 |  | [API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[Logs Insights](https://000008.awsfcaj.com/4-cloud-watch-logs/4.2-logs-insights/) |
| 5 | - Compare REST calls, message counts and WebSocket connection minutes with the estimate. Record the observation period and identify any figures still based on assumptions.<br>- Review the demo instructions, screenshots and steps for stopping the simulator. | 24/12/2026 |  | [AWS Pricing Calculator](https://calculator.aws/)<br>[Cost Explorer](https://000034.awsfcaj.com/)<br>[AWS Budgets](https://000007.awsfcaj.com/) |

### Week 12 Achievements:

* **Expected outcome** — A per-channel test record with the revision tested and the state after refresh. Keep mock results, AWS measurements and outstanding checks separate.
* Bilingual frontend instructions with credentials hidden in screenshots and a short list of steps to take after the demo.
