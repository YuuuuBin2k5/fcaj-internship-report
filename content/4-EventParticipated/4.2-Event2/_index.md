---
title: "Event 2"
weight: 2
chapter: false
pre: "<b>4.2. </b>"
---

# Summary Report: AWS Student Community Day Vietnam 2026

**Event information**

* **Event:** AWS Student Community Day Vietnam 2026
* **Date and time:** Saturday, 21 November 2026, 09:00–11:30 (GMT+7).
* **Location:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City.
* **Role:** Attendee.
* **Event page:** [AWS Student Community Day Viet Nam 2026](https://www.meetup.com/aws-sbg-at-hcmc-univ-of-foreign-languages-and-info-tech/events/317238332/) on Meetup (co-organized by the alliance of four AWS Student Builder Groups in Ho Chi Minh City: HCMUTE, SGU, HUFLIT, and PTIT).

### Event Objectives

* Bring together students interested in Cloud Computing and AI from four universities in Ho Chi Minh City through the AWS Student Builder Group alliance (HCMUTE, SGU, HUFLIT, and PTIT).
* Offer practical viewpoints on enterprise cloud security, focusing on responsibility boundaries, access control, protection of sensitive data, and activity auditing.
* Give student representatives a stage to share their learning journeys, club-building lessons, and ways to turn lab practice into real projects and community articles.

### Speakers

* **Guest speakers (opening & security sessions)** – Shared perspectives on how students build hands-on experience and the security principles organizations apply when running workloads on the cloud.
* **Nguyễn Hoàng Phúc & Hồ Đăng Thái Duy (AWS Student Builder Group HCMUTE)** – Shared the journey from an AWS Cloud Club to an AWS Student Builder Group with 55 members in its first year and how to overcome hesitation when taking on new challenges.
* **Gia Hao Truong & Lương Cẩm Đào (AWS Student Builder Group SGU)** – Shared learning activities and community contributions at Saigon University (Lương Cẩm Đào also spoke on Amazon SQS at [FCAJ Community Day](../4.1-event1/)).
* **Trung Kiên (AWS Student Builder Group HUFLIT)** – Represented HUFLIT, sharing campus activities and experience organizing an AWS student community.
* **Trần Đoàn Công Lý & Thi Lê Ngọc (AWS Student Builder Group PTIT)** – Represented the Posts and Telecommunications Institute of Technology, sharing their cloud learning journeys and student initiatives.

### Key Highlights

#### Supporting young builders

* The opening session emphasized pairing university coursework with a practical problem small enough to build and test end to end.
* Rather than waiting until a project feels finished to share it, students can present what already works, point out open questions, and gather feedback early to adjust direction.

#### Enterprise cloud environment security

* **Shared Responsibility Model:** Clarifying which layers AWS secures versus what the application team owns, including identities, configurations, and application data.
* **Principle of least privilege:** Granting each user and service only the specific permissions required to access the resources it genuinely needs.
* **Protecting sensitive data and auditing activity:** Handling credentials and secrets carefully, and recording user actions and resource changes so teams can trace what happened during an incident.

#### Stories from four AWS Student Builder Groups

* Student representatives from **HCMUTE, SGU, HUFLIT, and PTIT** walked through their campus activities, workshop routines, and ways to keep student tech communities active.
* **HCMUTE**'s speakers (Hồ Đăng Thái Duy and Nguyễn Hoàng Phúc) recounted growing from an AWS Cloud Club into an AWS Student Builder Group of 55 members within its first year, encouraging newcomers to step into small roles early rather than holding back.

#### Interactive activities: Quiz Quest and Word Quest

* **Quiz Quest** let attendees quickly review cloud and technology concepts through group quiz questions.
* **Word Quest** encouraged students from different universities to team up, recognize AWS terms, and connect informally between sessions.

### Key Takeaways

#### Treating security as part of feature design

The security session helped me treat security decisions as part of designing each feature instead of saving them for deployment time. For every screen or API workflow, I should ask who is allowed to perform the action, which data truly needs to reach the browser, and how the application behaves when a session expires or an unauthorized request arrives.

#### The value of explaining your own work clearly

Hearing student speakers talk openly about starting from scratch, hitting snags, and finding their way forward reinforced the habit of documenting practice work. A concise note covering a lab exercise, the root cause of a bug, or a wrong assumption that was corrected helps me remember it better and gives teammates and newcomers something concrete to follow.

#### Sustaining self-study through a technical community

Compared with reading documentation on my own, alternating self-study with community events keeps my momentum steady. Bringing real questions from a project into discussions with students from other campuses reveals blind spots quickly and keeps me engaged with new cloud topics.

### Applying to Work

* **Enforcing session and action boundaries in the UI:** Building on the least-privilege IAM Lambda lab in [Week 8](../../1-worklog/1.8-week8/), when developing the OmniInbox Agent Portal I checked conversation ownership before enabling replies and handled `409` conflicts in [Week 9](../../1-worklog/1.9-week9/). In [Week 12](../../1-worklog/1.12-week12/), I cleared cached conversation state on sign-out or when an API returned `401` so stale data would not remain in the browser.
* **Locking down the HTTPS entry point and protecting sensitive details:** In [Week 11](../../1-worklog/1.11-week11/), I added a pre-build URL check requiring REST calls to go through the HTTPS CloudFront `/prod` path instead of calling API Gateway directly. I also reviewed and redacted credentials, session values, and tokens before saving screenshots and documentation.
* **Keeping clear diagnostic trails when collaborating:** Carrying forward the idea of tracking actions and changes, I applied message-ID filtering while studying CloudWatch Logs Insights in [Week 10](../../1-worklog/1.10-week10/) and included reproducible steps and supporting clues whenever reporting integration issues to the backend team.

### Event Experience

#### Connecting across four university communities

The event fell on Saturday morning, 21 November, during [Week 8](../../1-worklog/1.8-week8/), just as I was connecting Lambda, SQS, and DynamoDB concepts to OmniInbox. As a student at Ho Chi Minh City University of Technology and Education (HCMUTE), I felt an immediate connection to the story of HCMUTE's first year as a Student Builder Group. It was also great to see Lương Cẩm Đào (SGU) again after her Amazon SQS talk at [FCAJ Community Day on 31 October](../4.1-event1/). Quiz Quest and Word Quest loosened up the room and made it easy to chat with students from the other campuses.

#### Looking at cloud security from the frontend side

Right before the event, my Week 8 practice focused mainly on backend IAM roles for starting and stopping EC2 instances. Listening to the enterprise cloud security session broadened my perspective to the browser side: even when backend authorization is enforced, leaving stale conversation data after a `401` response, pointing to the wrong API endpoint, or accidentally exposing a token in a screenshot creates real risk. That perspective stayed with me as I moved into building the Agent Portal and preparing the CloudFront configuration over the following weeks.

#### Some event photos

![Check-in photo with a friend at AWS Student Community Day Vietnam 2026 on 21 November 2026]({{< asset "images/events/student-community-day-21-11.jpg" >}})

![Holding Visitor Passes at the AWS office in Bitexco Financial Tower on 21 November 2026]({{< asset "images/events/student-community-day-21-11-pass.jpg" >}})

*AWS Student Community Day Vietnam 2026, 26th Floor, Bitexco Financial Tower, Ho Chi Minh City, 21 November 2026.*
