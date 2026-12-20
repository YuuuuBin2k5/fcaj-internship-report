---
title: "Event 1"
weight: 1
chapter: false
pre: "<b>4.1. </b>"
---

# Summary Report: FCAJ Community Day

**Event information**

* **Event:** FCAJ Community Day
* **Date and time:** Saturday, 31 October 2026, 09:00–12:00 (GMT+7).
* **Location:** Bitexco Financial Tower, Ho Chi Minh City.
* **Role:** Attendee.
* **Video:** [First Cloud AI Journey: Community Day 31/10](https://www.youtube.com/watch?v=qRSxBAPYttM) on the AWS Study Group channel.

### Event Objectives

* Help students getting started with AWS choose learning resources, practice through labs, and prepare for an internship project.
* Share practical experience with AI in software development and building a habit of contributing to open source.
* Show how developers choose AWS services for three different applications, including a browser game, a personality quiz, and an AI content generator.

### Speakers

* **Minh Tuấn** – FPT University student and FCAJ intern. He shared a learning path for students new to AWS.
* **Đức (Henry)** – Head of Engineering. He explained how his team uses AI throughout the software development process.
* **Khanh Duong** – FCAJ intern. He presented a browser game built during a three-month internship.
* **Thịnh Nguyễn** – Cloud Engineer. He introduced AWS Lambda Web Functions.
* **Luong Cam Dao** – Presented an asynchronous processing workflow built with Amazon SQS.
* **Hưng Trần** – AWS CDK contributor. He shared how to get started in open source and keep contributing.

### Key Highlights

#### Getting started with AWS

* Minh Tuấn suggested learning the basics on **AWS Skill Builder**, taking a short quiz, and choosing a related AWS Study Group lab. He also introduced AWS Cloud Quest as a way to practice through tasks in a game.
* After each lab, students can record errors, how they fixed them, and which resources to delete. Those notes can become the starting point for an article on AWS Builder Center.

#### Using AI in software development

* Henry described how his team brings AI into early discussions. While the team is still deciding how to approach a feature, open-ended questions help them explore several options before writing code.
* For AI-assisted interface changes, the team checks user workflows with end-to-end tests, before-and-after screenshots, or screen recordings. They also moved lint checks and database migrations to a shared server to cut down on time spent waiting for local tasks to finish.

#### Three months of internship experience through a browser game

* The demo showed a turn-based card game where players could build decks, play against each other, and check their rankings. Lambda and DynamoDB handled moves during a match. When many matches ended together, SQS queued the results for processing.
* One detail that stood out to me was how the team handled a player's turn expiring. Repeatedly checking the queue generated requests even when there were no messages. The team moved the timing logic to **Amazon EventBridge**.
* The speaker also covered how to assign IAM permissions by function, manage secrets with AWS Secrets Manager, and define infrastructure with AWS CDK.

#### AWS Lambda Web Functions

* Thịnh Nguyễn used an MBTI personality quiz built with CloudFront and Lambda Web Functions to show how one execution environment can handle several HTTP requests concurrently.
* In the demo, the first request took about **186 ms**, and subsequent requests took about **13 ms**. Seeing the two timings side by side helped me understand the effect of a Lambda cold start. The figures apply to that particular run.

#### Asynchronous processing with Amazon SQS

* In Luong Cam Dao's example, the user had to wait for Amazon Bedrock to finish generating content before receiving a response. With SQS in place, the API could queue the request and return a `pending` status while a separate worker continued processing it.
* I watched the speaker create a queue and send and receive messages through the AWS console and code. The session also covered when to use a FIFO queue to preserve the order of messages within a group.
* The *visibility timeout* temporarily hides a message after a worker receives it. The worker can extend this period if the task takes longer than expected. Messages that fail repeatedly can be moved to a *dead-letter queue* for investigation.

#### Getting started with open source

* Hưng Trần suggested looking for issues labeled `good first issue` or taking on one item from a checklist in a larger refactoring project.
* Drawing on his contributions to AWS CDK, he described how he follows AWS feature announcements, checks whether a project already supports a feature, and submits a small pull request that a maintainer can review easily.

### Key Takeaways

#### Learning and career development

I can start a lab with a specific question. For SQS, I wanted to know what happens if a program receives a message and stops halfway through processing it. That question gives me something to watch for during the lab and a reason to look up a particular section of the documentation.

#### Choosing a service for the task

The card game had two distinct needs. A queue could hold match results until a worker was ready to process them. For a player's turn, the important question was when the game should take the next action. That distinction helped me understand why the team chose EventBridge for the timer.

#### Reviewing software changes

The sessions on AI and open source gave me a practical way to explain a code change to another developer. A short description of the bug, steps to reproduce it, and the result after the fix make it easier for a reviewer to understand the change and check it independently.

### Applying to Work

* **Tracing a message.** When I worked on OmniInbox in the following weeks, I identified [three points to track](../../1-worklog/1.10-week10/) between the Customer Simulator and the Agent Portal. These were when the customer clicked Send, when the API returned `QUEUED`, and when the agent saw the message. Stopping at the API response would leave out the time the recipient was still waiting.
* **Checking for duplicates.** In the simulation, I saw a reply appear twice when the WebSocket event arrived before the HTTP response. I compared message IDs and checked the history again after refreshing the page. This also catches a case where the total count looks correct because a duplicate hides a missing message.
* **Writing tests.** In [Week 12](../../1-worklog/1.12-week12/), I used Playwright to simulate two agents claiming the same conversation. Alongside the `409` response, I checked whether the agent whose claim failed could still see the draft they had been typing.

### Event Experience

#### Watching the two demos

In the card game demo, I noticed that the turn passed automatically to the opponent when a player took no action. From a player's perspective, that was all there was to it. Hearing Khanh Duong describe how often the backend checked the queue made me realize that even the way a timer is implemented can affect costs. In the MBTI quiz, the extra wait on the first visit gave me another glimpse of what was happening on the backend.

#### What I looked into after the event

The example I remember best was the SQS queue for Amazon Bedrock content generation. The `pending` status raised a question for me. If the worker had already accepted the task and then stopped, what would happen to the user's request?

While writing my [Week 6 worklog](../../1-worklog/1.6-week6/), I read more about the *visibility timeout*. I learned that SQS can deliver a message again if the worker has not deleted it before the timeout expires. That gave me a question to ask when reviewing an asynchronous workflow. What would the user see if the same request were processed twice?

#### Some event photos

![Check-in photo at FCAJ Community Day on 31 October 2026]({{< asset "images/events/community-day-31-10.png" >}})

*FCAJ Community Day, Bitexco Financial Tower, Ho Chi Minh City, 31 October 2026.*
