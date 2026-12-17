---
title: "Week 10 Worklog"
weight: 10
chapter: false
pre: "<b>1.10. </b>"
---

### Week 10 Objectives:

* Prepare the frontend to call the API through CloudFront and make it easier to check who owns a conversation while reading it.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 3 | - Compared the English and Vietnamese Hugo pages with the FCAJ template. Restored the daily table format and the Workshop subsections.<br>- Checked the links from the worklog index to the weekly pages after the build. | 08/12/2026 | 08/12/2026 | [FCAJ template](https://github.com/thienluhoan/fcj-workshop-template)<br>[Hugo · 61446b1](https://github.com/YuuuuBin2k5/fcaj-internship-report/commit/61446b1) |
| 5 | - Reworked the conversation list, message timeline, reply box and handover controls.<br>- Added a pre-build check for an HTTPS CloudFront REST URL ending in `/prod`. The WebSocket client uses a separate address. | 10/12/2026 | 10/12/2026 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html) |

### Week 10 Achievements:

* I moved the conversation details and handover button next to the reply box. Agents can now read the latest messages while passing a conversation to a colleague.
* The build check now flags a REST URL that points directly to API Gateway. The team can catch that configuration error locally before packaging the frontend.
