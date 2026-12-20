---
title: "Week 11 Worklog"
weight: 11
chapter: false
pre: "<b>1.11. </b>"
---

### Week 11 Objectives

* Prepare the frontend to call the API through CloudFront and make it easier to check who owns a conversation while reading it.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Tue | **At the office**<br>Compared the English and Vietnamese Hugo pages with the FCAJ template. Restored the daily table format and the Workshop subsections. | 08/12/2026 | 08/12/2026 | [FCAJ template](https://github.com/thienluhoan/fcj-workshop-template) |
| Tue | Checked the links from the worklog index to the weekly pages after the build.<br>*What I learned*<br>A successful Hugo build can still contain broken links. I need to follow links from the index in both languages. | 08/12/2026 | 08/12/2026 | [Hugo · 61446b1](https://github.com/YuuuuBin2k5/fcaj-internship-report/commit/61446b1) |
| Thu | Reworked the conversation list, message timeline, reply box and handover controls.<br>*Review* — Compare the same request in the Network panel and Postman. If HTML replaces JSON, check the URL and CloudFront origin selection. | 10/12/2026 | 10/12/2026 | [CloudFront · afe1124](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/afe1124068523517f790528e62684f888f8c868e)<br>[Browser testing](https://000135.awsfcaj.com/4-test-front-end/) |
| Thu | Added a pre-build check for an HTTPS CloudFront REST URL ending in `/prod`. The WebSocket client uses a separate address.<br>*Review* — Review the lab configuration and identify what changes when OmniInbox routes REST requests through CloudFront.<br>*Review* — Choose a sample request and check its method, path, HTTP status and response body. | 10/12/2026 | 10/12/2026 | [CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesCacheBehavior.html)<br>[API Gateway WebSocket](https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html)<br>[API Gateway configuration](https://000135.awsfcaj.com/2-config-api-gw/)<br>[Testing with Postman](https://000135.awsfcaj.com/3-test-api-by-postman/) |
| Thu | Reviewed the URL validation rules in the pre-build configuration tests.<br>*Review* — Use the timestamp of a failed browser request to locate the corresponding Lambda invocation in CloudWatch Logs.<br>*Review* — Identify the metric, threshold and evaluation period that determine when an alarm changes state. | 10/12/2026 | 10/12/2026 | [CloudFront · afe1124](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/afe1124068523517f790528e62684f888f8c868e)<br>[Reading logs](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-1-cloudwatch-log/)<br>[Interpreting alarms](https://000085.awsfcaj.com/2-cloudwatch-monitor/2-3-cloudwatch-alarm/) |

### Week 11 Achievements

* I moved the conversation details and handover button next to the reply box. Agents can now read the latest messages while passing a conversation to a colleague.
* The build check now flags a REST URL that points directly to API Gateway. The team can catch that configuration error locally before packaging the frontend.
* **Bilingual navigation.** When following a link from the index, I need to check the week number, topic and language on the destination page. A working link can still take a reader from Vietnamese to English by mistake.
* **Connection settings.** I check the HTTPS address for REST through CloudFront, including the `/prod` path, separately from the `wss://` address for WebSocket. If the inbox loads the history but receives no live updates, I would check the WebSocket connection first.
* **Runtime mode.** The [configuration tests](https://github.com/YuuuuBin2k5/fcaj-omniinbox-frontend/commit/afe1124068523517f790528e62684f888f8c868e) also cover accidentally leaving mock mode enabled. Otherwise the team could see sample messages in the inbox and mistake them for evidence of an AWS connection.
