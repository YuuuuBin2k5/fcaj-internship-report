---
title: "Week 6 Worklog"
weight: 6
chapter: false
pre: "<b>1.6. </b>"
---

### Week 6 Objectives

* Write up the talks from FCAJ Community Day on 31 October and understand how a queue helps an application handle slow tasks.

### Tasks to be carried out this week

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Tue | **At the office**<br>Wrote the event report in Vietnamese and English, checked the speakers’ names and added my photo.<br>For the SQS session, I focused on what happens when an AI task runs slowly or fails halfway through.<br>*What I learned*<br>If a task outlasts the SQS visibility timeout, another worker may receive the same message. I need to account for duplicate processing. | 03/11/2026 | 03/11/2026 | [FCAJ Community Day](../../4-eventparticipated/4.1-event1/)<br>[SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)<br>[SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)<br>[Event 1 · 77f86f7](https://github.com/YuuuuBin2k5/fcaj-internship-report/commit/77f86f7610fffd2d25429f12f7c2e4c9e42eca65) |

### Week 6 Achievements

* I finished my [FCAJ Community Day report](../../4-eventparticipated/4.1-event1/). The example I remember best was an app that lets the user know a request has been queued while an AI task runs in the background.
* If a worker has not deleted a message when the visibility timeout expires, another worker can receive it. That helped me understand why a task might run twice.
* **Processing time.** Suppose a message is hidden for 30 seconds but an AI task takes 45 seconds. After 30 seconds another worker could receive the message while the first worker is still busy. This is why I would compare the visibility timeout with actual processing times.
* **Repeated delivery.** A worker might save a result and stop before deleting the message. On the next delivery, the worker should check the request ID before saving another result. In a messaging app, I would also count how many times the message appears in the history.
* **Isolating failures.** When using a dead-letter queue (DLQ), it helps to distinguish temporary failures from invalid data. Replaying a message with a missing field will not supply that field. Before replaying it, I would investigate the cause and check whether a result was already saved.
