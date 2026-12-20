---
title: "Internship Report"
weight: 1
chapter: false
---

# Internship Report

As a Software Engineering student, I joined the First Cloud AI Journey (FCAJ) programme at AWS Vietnam. My team, localhost, built **OmniInbox**, a shared inbox where support agents can read and reply to messages from several channels in one place.

**[Watch the OmniInbox demo on YouTube](https://www.youtube.com/watch?v=oyU8aZz6aiY)** · 16:32

## Student profile

&emsp; **Full Name:** Đào Nguyễn Nhật Anh

&emsp; **Phone Number:** 0786759178

&emsp; **Email:** daonguyennhatanh0910@gmail.com

&emsp; **University:** Ho Chi Minh City University of Technology and Engineering

&emsp; **Major:** Software Engineering

&emsp; **Class:** 23110CLCST3

## Internship details

&emsp; **Host organisation:** Amazon Web Services Vietnam (AWS Vietnam)

&emsp; **Internship position:** Intern, Workforce Bootcamp - First Cloud AI Journey

&emsp; **Internship supervisor:** Lữ Hoàn Thiện

&emsp; **Start date:** 1 October 2026

&emsp; **End date:** To be confirmed

## My project role

My main strength is backend development. For OmniInbox, I took the lead on the frontend for the Agent Portal and Customer Simulator. I also helped the backend team check WebSocket connection permissions and wrote tests for two connections trying to use the same single-use ticket.

I started with two browser tabs so I could try both sides of a conversation. When the team deployed the system to AWS in Sydney, I integrated the REST API and WebSocket connection. I checked that messages reached the right conversation and appeared exactly once after a page reload.

One bug I remember involved two agents trying to claim the same conversation. The agent typing a reply could lose their draft. I changed the inbox to preserve the draft when an update conflicted with another agent’s changes and wrote a Playwright test for it. I documented the checks in [section 5.4.1](5-workshop/4-testing-demo/1-message-flow/).

## Contents

1. [Worklog](1-worklog/)
2. [Project Proposal](2-proposal/)
3. [Blog Posts](3-blogsposted/)
4. [Events Attended](4-eventparticipated/)
5. [Workshop](5-workshop/)
6. [Self-Assessment](6-self-evaluation/)
7. [Sharing and Feedback](7-feedback/)
