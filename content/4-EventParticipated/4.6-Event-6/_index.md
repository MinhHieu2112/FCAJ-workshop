---
title: "Event 6"
date: 2026-12-05
weight: 6
chapter: false
pre: " <b> 4.6. </b> "
---

# AWS Re:Invent Watch and Build Party

## Event overview

- **Event:** AWS Re:Invent Watch and Build Party
- **Organizer:** AWS First Cloud AI Journey (FCAJ) Community
- **Main speaker:** Anh Tinh (AWS Community Builder)
- **Format:** Technical talk, live Kiro demonstration, and hands-on mini-hackathon
- **Recording:** [AWS Re:Invent Watch and Build Party (YouTube)](https://www.youtube.com/watch?v=khOaNuF2U58)

I attended this Watch and Build Party to experience building a full-stack application under a strict 50-credit budget in **Kiro**, learn how the **AI-DLC (AI-Driven Development Life Cycle)** works in practice, and see how **Kiro Bot**, **Harness**, **MCP**, and **Memory** coordinate multi-session workflows.

---

## Main content & participant experience

### 1. Hackathon rules, deliverables & resource constraints (Host)
![Overview](/images/Cartograph/4-EventParticipated/Event_6/Event_6.1.png)
At the start of the event, the Host laid out the core challenge: using a limited allocation of **50 free credits** on Kiro to build a basic full-stack application (frontend, backend, and simple APIs) and deploy it to an **AWS Free Tier** account.

- **Provided resources:** The organizers shared three QR codes covering a starter GitHub repository with pre-configured Markdown files and Kiro skills, hackathon guideline prompts encouraging practical problem-solving, and the submission form.
- **Required deliverables:** To qualify for evaluation and the Lucky Draw, teams had to submit:
  1. A renamed GitHub repository containing the full source code and project artifacts (committed before the end-of-day cutoff for grading via email).
  2. A LinkedIn (or AWS Builder Center) post featuring architecture diagrams or screenshots, event hashtags, and concise formatting without excessive emojis.
- **Environment setup & pacing:** The Host walked attendees through workspace directory selection, Kiro operating modes (`Normal`, `Read-only`, `YOLO`), and budget discipline—treating the 50-credit cap like a real production cost constraint when choosing models. By submission close (after resolving a LinkedIn URL formatting issue on the Google Form), **51 submissions** were recorded, followed by a duck-race Lucky Draw weighted by team size, prizes, and a group photo.

---

### 2. Kiro, AI-DLC, Harness and Bot vs. Session
![Overview](/images/Cartograph/4-EventParticipated/Event_6/Event_6.2.png)
#### Setting up Kiro & understanding AI-DLC
Signing in with a Google/Gmail account grants 50 free credits and access to multiple model families (Claude, ChatGPT, and Amazon models). Compared to a traditional SDLC—which requires larger teams and longer cycles across planning, requirement analysis, design, implementation, testing, deployment, and maintenance—AWS frames **AI-DLC** as a continuous human-in-the-loop cycle where AI proposes plans and tasks for engineers to review and approve.

The speaker also highlighted AWS re:Invent updates enabling remote control from a mobile phone while a workstation runs tasks at home, and explained a common pitfall I have encountered in project work: stretching one chat session too long causes the AI to lose focus and accidentally break unrelated code.

#### Harness & MCP integration
The speaker introduced the concept of a **Harness**—the surrounding tooling and runtime environment orchestrating an AI model, similar to equipping a chef with proper kitchen tools rather than just a recipe. During the live demo:
- Kiro walked through configuring an **MCP (Model Context Protocol)** integration (such as connecting **Figma**) directly from natural-language prompts without manual setup expertise.
- In the **Harness settings** panel, the speaker showed how developers can switch underlying engines or models (for instance, moving to Claude Code or a local model) once credits run out while preserving continuity on the same project.

#### Kiro Bot, context window management & Memory
To avoid context degradation, the speaker contrasted a single **Session** against **Kiro Bot** (framed as a Personal Digital Assistant):
- In a standalone Session, once the context window reaches roughly **70%**, auto-compaction summarizes earlier messages—risking loss of critical details and increasing token overhead from re-reading long histories.
- **Kiro Bot** avoids this by acting like a Project Manager: it spawns isolated sub-sessions for research, coding, or drafting tasks in parallel.

In the hands-on demo, Kiro Bot cloned the starter repo, selected the workspace, and spawned parallel sessions to implement code and draft the LinkedIn post simultaneously. Finally, the speaker demonstrated **Memory / Lesson Learning**, where Kiro Bot retains technical lessons and user preferences across projects, and users can explicitly confirm or instruct it to remember rules with 100% confidence.

---

### 3. Audience Q&A and peer discussions
![Overview](/images/Cartograph/4-EventParticipated/Event_6/Event_6.3.png)
Several interactions between attendees and the speaker clarified key concepts during the session:
- **Traditional SDLC baseline:** Attendees recapped the seven core SDLC phases (planning, requirement analysis, design, code implementation, testing, deployment and maintenance) as the benchmark for AI-DLC comparison.
- **Clarifying Harness:** Another attendee offered a practical analogy comparing Harness to preparing a kitchen environment so the same recipe yields much better results.
- **MCP & model routing:** Attendees asked how to wire Figma's MCP server inside Kiro and how to route across multiple free AI tools effectively.
- **Bot vs. Session workflow:** An attendee noted a useful split—using **Bot** for architectural planning and direction, and dedicated **Sessions** for focused coding to prevent context overflow.

---

## Key takeaways & application

- **Managing context windows deliberately:** Keep implementation sessions focused and short rather than letting a single conversation cross ~70% context capacity and trigger lossy auto-compaction; delegate independent subtasks to separate sessions.
- **Designing around model routing and budget constraints:** Working under a 50-credit limit reinforced choosing lighter models for routine steps, reserving stronger models for planning or hard debugging, and relying on an interchangeable Harness when quotas are exhausted.
- **Persistent project memory & human approval:** Combining structured Markdown/skills files with verified memory rules preserves engineering conventions across tasks, while keeping human approval checkpoints ensures AI changes stay aligned with the intended architecture.

## Event photos

![AWS Re:Invent Watch and Build Party](https://img.youtube.com/vi/khOaNuF2U58/maxresdefault.jpg)

***Figure 1. Recording thumbnail of the AWS Re:Invent Watch and Build Party event.***

## Conclusion

Participating in the **AWS Re:Invent Watch and Build Party** gave me practical hands-on experience combining Kiro Bot, MCP integrations, and strict credit budgeting to take an idea from starter repository to full-stack implementation and AWS Free Tier deployment. The insights on AI-DLC, Harness portability, and context isolation are directly applicable to how I organize AI-assisted development workflows in my own projects.
