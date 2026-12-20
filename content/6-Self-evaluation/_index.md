---
title: "Self-Assessment"
weight: 6
chapter: false
pre: "<b>6. </b>"
---

I joined the First Cloud AI Journey internship at AWS Vietnam on 1 October 2026. This assessment covers my work through 20 December 2026.

I built the OmniInbox interface and tested message delivery. I also helped the backend team by writing a test for two WebSocket connections trying to use the same ticket. I used to stop testing once a message appeared on screen. Now I also reload the page to check that the message is still there and appears only once.

| No. | Criterion | My assessment | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Professional knowledge & skills** | I built the React interface and connected it to Cognito, REST and WebSocket. I still need help from teammates when tracking down infrastructure issues. | ☐ | ☑ | ☐ |
| 2 | **Ability to learn** | I started with a local simulation and learned to trace a message through the browser, CloudWatch and conversation history. | ☑ | ☐ | ☐ |
| 3 | **Initiative** | While waiting for integration, I prepared Playwright tests so the team could check each flow separately. | ☑ | ☐ | ☐ |
| 4 | **Sense of responsibility** | I followed up on the incorrect channel label until I could verify the fix on the release served by CloudFront. | ☑ | ☐ | ☐ |
| 5 | **Discipline** | I kept results by test run, but on one occasion I saved the CSVs and missed the screenshots at the time of measurement. | ☐ | ☑ | ☐ |
| 6 | **Openness to feedback** | After discussing updates with the backend developer, I added checks for the conversation version before sending changes. | ☑ | ☐ | ☐ |
| 7 | **Communication** | I can explain how to reproduce a bug. My reports sometimes take too long to get to the part where I need help. | ☐ | ☑ | ☐ |
| 8 | **Teamwork** | We agreed when to retry a failed message so everyone could record its original state first. | ☑ | ☐ | ☐ |
| 9 | **Professional conduct** | I reviewed the AWS Console screenshots for sensitive details to blur before including them in the report. | ☑ | ☐ | ☐ |
| 10 | **Problem-solving skills** | I reproduced a case where a WebSocket event arrived before the send response and fixed the duplicate message in the inbox. | ☑ | ☐ | ☐ |
| 11 | **Contribution to project/team** | Alongside the Portal and Simulator, I built a CSV export tool and documented how to check the message flows. | ☑ | ☐ | ☐ |
| 12 | **Overall** | I took the frontend from a prototype to AWS. I still need to improve how I diagnose issues and hand over results. | ☐ | ☑ | ☐ |

### What I want to improve

**Plan the evidence before the test.** I saved the measurements for R1809 but missed the original screenshots of the REST and WebSocket tables. I captured both during R1810. Next time I will list the screens I need in advance and check the files while both browser sessions are still open.

**Keep bug reports short and precise.** In MF-10, I could confirm that the Portal displayed one message. The team needed a separate check to establish the order in which the two Lambda functions wrote to the database. I will start each report with the release, steps and observed result, then specify what I need a teammate to verify.

The [performance measurements](../5-workshop/4-testing-demo/4-performance-demo-video/) and [message flow tests](../5-workshop/4-testing-demo/1-message-flow/) document both examples.
