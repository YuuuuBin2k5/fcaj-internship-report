---
title: "Blog 4"
weight: 4
chapter: false
pre: "<b>3.4. </b>"
---

# Moving recurring jobs from crontab on EC2 to EventBridge Scheduler and AWS Lambda

*Original post by Dương Trung Nam · [AWS Study Group post](https://www.facebook.com/groups/awsstudygroupfcj/posts/2376039456494346/) · [Trung Nam’s article and diagram](https://trungnam05.github.io/fcaj-workshop-report/3-blogsposted/3.4-blog4/)*

## One schedule, three emails

A store wants a daily sales report at 8 a.m. If every EC2 instance has the same `crontab` entry, the number of emails depends on how many instances are running. Assume each instance sends once and the application neither catches up on missed runs nor filters duplicates.

| At 8 a.m. | Result |
| --- | --- |
| One instance is running | The store receives one email. |
| The only instance is restarting until 8:05 | The store misses that morning’s report. |
| Auto Scaling has increased capacity to three instances | All three instances send the report. |

## Moving the schedule off the servers

In this example, [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/schedule-types.html) manages one schedule using `cron(0 8 * * ? *)` in the `Asia/Ho_Chi_Minh` time zone. At the scheduled time, [Scheduler invokes AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/with-eventbridge-scheduler.html) to calculate sales and pass the report to the email service. Adding EC2 instances to serve more customers does not create extra schedules.

## What if Lambda times out?

One detail I could easily have missed is that the email service might accept the request before Lambda records the outcome. An immediate retry could deliver two copies even with a single schedule.

If the email service supports idempotency keys, the application could combine the store ID, report type and reporting date into a key such as `store-01:sales:2026-12-18`. Retries for the same report reuse that key. The next day’s report gets a new one.

In [OmniInbox tests MF-06 and MF-11](../../5-workshop/4-testing-demo/1-message-flow/), I saw why a confirmed failure and an uncertain outcome need different handling. In MF-06, I retried a `FAILED` message once. Its status changed to `SENT`, its `messageId` stayed the same and it appeared only once in the history. In MF-11, I checked that the app did not automatically resend a message while the outcome was `UNKNOWN`.
