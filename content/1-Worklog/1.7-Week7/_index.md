---
title: "Week 7 Worklog"
weight: 7
chapter: false
pre: "<b>1.7. </b>"
---

### Week 7 Objectives:

* Explore how Lambda gets permissions, how it processes queued work and how to retrieve the messages in one conversation.

### Tasks to be carried out this week:

*Proposed study dates. The actual dates and lab results still need confirmation.*

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 3 | - Read the example that starts and stops tagged EC2 instances. Separate the code that selects instances from the API calls.<br>- Match those calls to the permissions granted by the Lambda execution role. | 17/11/2026 |  | [Lambda execution role](https://000022.awsfcaj.com/4-createroleforlambda/)<br>[Lambda & EC2](https://000022.awsfcaj.com/5-createlambdafunction/) |
| 5 | - Revisit the Community Day example and trace a message from SQS to Lambda.<br>- Consider a failure just after a database write. Work out how to recognise a previously processed message on retry. | 19/11/2026 |  | [Lambda & SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html)<br>[SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) |
| 6 | - Review `GetItem` and `Query` in the DynamoDB lab. Sketch a conversation with three messages, two of them sent in the same second.<br>- Choose keys that preserve time order and distinguish the two messages. | 20/11/2026 |  | [DynamoDB CLI](https://000039.awsfcaj.com/1-lhol/1.2/)<br>[DynamoDB keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |

### Week 7 Achievements:

* **Expected outcome** — A sample table using the conversation ID as the partition key and a timestamp plus message ID as the sort key. A separate note should explain how to check the message ID on retry to avoid duplicate writes.
