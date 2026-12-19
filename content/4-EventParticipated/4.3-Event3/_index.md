---
title: "Event 3"
weight: 3
chapter: false
pre: "<b>4.3. </b>"
---

# Summary Report: AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City

**Event information**

* **Event:** AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City
* **Date and time:** Saturday, 5 December 2026, 09:00–12:00 (GMT+7).
* **Location:** 26th Floor, Bitexco Financial Tower, Ho Chi Minh City.
* **Role:** Attendee.
* **Event page:** [AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City](https://luma.com/2ji5zv18) on Luma.
* **Video:** [AWS Re:invent Watch and Build Party](https://www.youtube.com/watch?v=khOaNuF2U58) on the AWS Study Group channel.

### Event Objectives

* Update local builders on AI-assisted software development highlights from AWS re:Invent 2026, centered on **Kiro** (inspired by session `DVT207`: *Learn new AI development skills with Kiro*).
* Introduce **AI-DLC** (*AI-Driven Development Lifecycle*) and demonstrate how Kiro Crew and Kiro Bot structure context, developer approvals, and file-based decisions across a project.
* Run **Build Time**, a 90-minute Mini-Hackathon challenging teams to build a full-stack application under a 50-credit budget and share their repository and recap with the community.

### Speakers

* **Tịnh** – AWS Community Builder. Delivered the *Kiro & AI-DLC* session, recapped Kiro updates from AWS re:Invent 2026, and gave a live demo of Kiro Crew, Agent Harness, and Kiro Bot.
* **Co-organizing and facilitation team** – AWS First Cloud AI Journey and AWS Student Builder Group HUFLIT, along with event hosts (IT An, Danh Hoàng Hiếu Nghị) and on-site coordinators (MC, Kiệt, Lực). They introduced the Mini-Hackathon rules, assisted with Kiro account setup, and ran submissions and the Lucky Draw.

### Key Highlights

#### Kiro updates from AWS re:Invent 2026 (DVT207)

* The *From Watch to Build* overview highlighted announcements inspired by re:Invent session `DVT207` (*Learn new AI development skills with Kiro*): **Kiro Web**, **Kiro for iOS and Android**, cross-device **Kiro memories**, **Kiro Crew**, and shared **Kiro Crew for Teams**.
* Attendees signed in to Kiro Crew using a Google/Gmail account to receive **50 free credits** and try multiple models (including Claude, OpenAI/ChatGPT, and Amazon models).

#### Kiro & AI-DLC: Structured human-in-the-loop workflows

* A simple analogy clarified each layer: the **Model** is the chef's brain, the **Harness** is the kitchen, recipes, and tools, and **Kiro** is the harness wrapped around the model.
* A goldfish illustration captured why long chats break down: as a project grows and a conversation drags on, the AI forgets earlier decisions (*context drift*) and hits automatic context-window compaction (around 70%).
* **AI-DLC in one sentence:** AI proposes and asks → the developer answers and approves → only then does work move to the next step → **everything is saved to files**.

#### Live demo of Kiro Crew, Agent Harness, and Kiro Bot

* The live demo configured an MCP server directly through chat (such as Figma MCP) and showed switching the underlying **Agent Harness** in Settings (for example Claude Code, OpenCode with local models, or Amazon Ergo) without losing the active session when credits run low.
* **Kiro Bot** acted as an orchestrator that spins up clean, isolated sub-sessions (such as web research) instead of crowding one thread with unrelated noise. The demo also covered workspace permission modes (`Normal`, `Read-only`, `Yolo`) and saved *Memory / Lessons Learned*.

#### Build Time – 90-minute Mini-Hackathon and Lucky Draw

* Teams of 2–5 (or solo participants) used a **Preparation GitHub** starter repository containing Markdown workflow guides and reusable skills (including an architecture-diagram skill) to build a full-stack application (frontend, backend, simple APIs, deployable on the AWS free tier) within the **50-credit** cap.
* Teams submitted a same-day GitHub repository link and a LinkedIn or AWS Builder Center post with the event hashtag via Google Form for post-event judging (around 51 entries recorded before closing).
* The morning wrapped up with an energetic **Duck Race** Lucky Draw and swag distribution including water bottles, PopSockets, tote bags, and Student Builder Group t-shirts.

### Key Takeaways

#### Separating the AI model from the harness around it

My biggest takeaway was that reliable output with AI depends less on switching models constantly and more on the harness surrounding them. Clear rules, MCP integrations, and explicit approval points are what keep changes predictable across multiple iterations.

#### Writing decisions to files to avoid context drift

The goldfish slide explained why a long conversation gradually drifts away from original requirements. Capturing requirements, edge cases, and accepted rules in repository files gives every fresh session the same reliable starting point.

#### Staying disciplined under time and resource limits

Working against a 90-minute clock and a 50-credit ceiling pushes teams to pick essential features first, break tasks into isolated chunks, and use credits deliberately. Reserving time at the end to verify that the integrated parts actually work matters just as much as writing code quickly.

### Applying to Work

* **Saving configuration and checks as repository files:** I followed the *everything saved to files* principle when finalizing the Sydney (`ap-southeast-2`) configuration, keeping the pre-build CloudFront `/prod` URL check in [Week 10](../../1-worklog/1.10-week10/), and documenting the frontend setup bilingually in [Week 11](../../1-worklog/1.11-week11/) instead of relying on scattered chat messages.
* **Keeping changes small and verifying before moving on:** While fixing fragile Agent Portal behaviors in [Week 11](../../1-worklog/1.11-week11/) — preserving drafts on `409`, checking conversation versions before writes, and deduplicating replies when WebSocket events arrive before HTTP responses — I isolated each change so it was easier to review without breaking adjacent flows.
* **Backing each step with automated checks:** I paired AI-DLC's step-by-step approval mindset with the Playwright `MF-01` through `MF-11` suite and 82 unit tests in [Week 11](../../1-worklog/1.11-week11/), verifying every interface change against real test output.

### Event Experience

#### The "goldfish" context-drift slide and Kiro Crew demo

During the *Kiro & AI-DLC* talk, the goldfish slide got an immediate laugh across the room because it matched what happens in everyday coding when a single AI thread grows too long. Watching Tịnh spin up isolated sub-sessions in Kiro Bot and switch `Agent Harness` inside Settings gave me a much clearer mental model for running AI tooling as a controlled workflow instead of letting one chat turn messy.

#### The Build Time atmosphere and Lucky Draw at Bitexco

Spending Saturday morning, 5 December, on the 26th floor of Bitexco — right between [Week 9](../../1-worklog/1.9-week9/) and [Week 10](../../1-worklog/1.10-week10/) of the internship — was a great change of pace. I enjoyed watching teams balance the 90-minute countdown against their remaining 50 credits, followed by the lively Duck Race Lucky Draw and photos with friends holding re:Invent 2026 swag before entering the final stretch of OmniInbox integration.

#### Some event photos

![Check-in photo with friends at AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City on 5 December 2026]({{< asset "images/events/watch-build-party-05-12-1.jpg" >}})

![With friends and event swag at AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City]({{< asset "images/events/watch-build-party-05-12-2.jpg" >}})

*AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City, 26th Floor, Bitexco Financial Tower, Ho Chi Minh City, 5 December 2026.*
