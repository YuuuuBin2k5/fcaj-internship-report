---
title: "Week 7 Worklog"
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

### Week 7 Objectives:

* Explore how Lambda gets permissions, how it processes queued work and how to retrieve the messages in one conversation.

### Tasks to be carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| Tue | **At the office**<br>Read through the Lambda example and identified where it filters EC2 instances by tag and where it calls the start and stop APIs.<br>Matched those calls to the permissions granted by the Lambda execution role.<br>*What I learned*<br>The tag filter selects the instances. The permissions of the IAM role determine whether the function can start or stop them. | 17/11/2026 | 17/11/2026 | [Lambda execution role](https://000022.awsfcaj.com/4-createroleforlambda/)<br>[Lambda & EC2](https://000022.awsfcaj.com/5-createlambdafunction/) |
| Thu | - Revisited the Community Day example and traced a message from SQS to Lambda.<br>- Examined how a retry could lead to a duplicate if a function failed just after writing a message to the database. | 19/11/2026 | 19/11/2026 | [Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| Fri | - Compared `GetItem` and `Query` using a sample conversation with three messages, two of them sent in the same second.<br>- Looked at how to keep the messages in chronological order and give each one a distinct key. | 20/11/2026 | 20/11/2026 | [DynamoDB CLI](https://000039.awsfcaj.com/1-lhol/1.2/)<br>[DynamoDB keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| Sat | - Attended AWS Student Community Day Vietnam. The security session got me thinking about how to limit the actions a user can take after signing in. | 21/11/2026 | 21/11/2026 | [AWS Student Community Day Vietnam](../../4-eventparticipated/4.2-event2/) |

### Week 7 Achievements:

* The EC2 example showed me how a Lambda function uses tags to select instances. Its IAM role grants permission to call `StartInstances` and `StopInstances`.
* The case that stood out to me was a function failing just after saving a message. SQS can deliver it again, so I need to check for duplicates using the original message ID when writing to the database.
* For two messages sent in the same second, I chose the conversation ID as the partition key and combined the timestamp and message ID in the sort key. This keeps the messages distinct and lets me use `Query` to retrieve the conversation history.
