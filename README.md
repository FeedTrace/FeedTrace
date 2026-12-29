# FeedTrace

**AI-powered customer feedback intelligence and product roadmap platform**

FeedTrace helps product teams decide what to build and explain why. It brings feedback from forms, GitHub Issues and Discord into one inbox. AI suggests what customers need, people review the evidence, and the team can follow each approved request through development to a published release.

> **Project status — Review 0 · Planning**
>
> This repository currently contains the project plan. The workflows, technology choices and APIs below describe the proposed product. There is no runnable application or live service in this repository yet.

[Customer example](#one-message-two-requests) · [Features](#five-phases-of-feedtrace) · [Scoring](#how-priority-is-calculated) · [Architecture](#proposed-architecture) · [API](#planned-rest-api) · [Sprint plan](#delivery-plan) · [Team](#team) · [Contributing](#working-on-feedtrace)

## The problem

A customer asks for a night theme in a form. A second person requests dark mode on GitHub. A third asks for a brightness slider on Discord. A team reading each channel separately may miss the repeated request. A team grouping everything under “screen brightness” may lose an important distinction.

FeedTrace keeps the original words behind every decision. A product manager should be able to open a release, find the development task, see why the requirement was prioritized and read the messages that supported it. A customer should be able to see what shipped without seeing anyone else's private feedback.

## One message, two requests

Imagine a music app team using FeedTrace. Meera submits this message through a feedback form.

> “Please add a night theme. Can I also listen offline?”

Another listener asks for a night theme on GitHub. Someone on Discord wants a brightness slider. Here is how the team could handle all three messages.

```mermaid
flowchart TD
    G["F18 · GitHub issue"] --> D["Dark Mode"]
    F["F17 · Meera's form"] --> D
    F --> O["Offline Play"]
    H["F19 · Discord post"] --> B["Brightness slider"]
    D --> R["Released in v2.0"]
    O --> P["Planned for later"]
    B --> Q["Still under review"]
    classDef source fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    classDef need fill:#f5f3ff,stroke:#8b5cf6,color:#4c1d95
    class G,F,H source
    class D,O,B need
    style R fill:#d1fae5,stroke:#059669,color:#064e3b
    style P fill:#fef3c7,stroke:#d97706,color:#78350f
    style Q fill:#f1f5f9,stroke:#64748b,color:#334155
```

**Follow the evidence for Dark Mode**

1. Priya, the product manager, reads both original messages (`F17` and `F18`), approves requirement `R7` and adds roadmap card `C9`.
2. Arjun, the developer, links the card to GitHub issue `#42`. When he closes it, the team can see the work is complete. The release stays private.
3. Priya approves and publishes `v2.0`. Meera receives one update about Dark Mode if she has verified her email and opted in. Offline Play stays on the roadmap.

The names and record IDs are examples. The important link works both ways. One message can support several requirements, and one requirement can have several supporting messages.

## Five phases of FeedTrace

| Phase | Who uses it | What they can do |
| --- | --- | --- |
| **1. Feedback acquisition** | Workspace admin, customer, support agent | Configure fields and validation rules, publish a hosted form or embed a widget. Connect a repository and a Discord channel. Search one inbox by keyword, source and date. |
| **2. AI feedback intelligence** | Support agent, analyst | Find separate needs in one message, see the exact supporting quotes, compare similar requests and review uncertain matches. |
| **3. Requirement management and prioritization** | Product manager, designer, quality analyst | Check an AI draft, edit its acceptance criteria, approve or reject it, correct evidence links and compare priority scores. |
| **4. Product roadmap and development** | Product manager, developer, release planner | Move approved work between stages, assign categories and release targets, link or create GitHub issues and associate milestones. |
| **5. Release and communication** | Release manager, customer, public visitor | Publish selected roadmap items and release notes, send relevant updates to eligible contributors and measure demand and delivery. |

### How AI helps the reviewer

1. **Extract needs.** Identify each actionable request and its category. A compliment alone can produce no requirement. Each suggested quote must appear in the original message.
2. **Compare meaning.** Search existing groups in the same workspace. “Night theme” and “dark mode” are likely matches. A brightness slider changes a different setting. Flag ambiguous phrases such as “too bright” for review.
3. **Draft a requirement.** Suggest a title, description and testable acceptance criteria. Show which details came from a customer and which the model proposed.
4. **Let a person decide.** A reviewer can edit, merge, split, reject or reassign a suggestion. Preserve the previous links, reviewer, time and reason so the original evidence remains recoverable.

For example, Meera asked for a night theme. **“When I reopen the player, my chosen theme is still active”** is a useful suggested acceptance test. Remembering the setting is a design proposal that Priya must confirm.

## How priority is calculated

The proposed score helps a product manager compare approved requirements. The manager makes the scheduling decision.

**Priority score = unique verified supporters × impact × confidence ÷ effort**

| Requirement | Supporters | Impact | Confidence | Effort | Score |
| --- | ---: | ---: | ---: | ---: | ---: |
| Dark Mode | 10 | 3 | 80% | 5 | **4.8** |
| Offline Play | 20 | 2 | 80% | 8 | **4.0** |

These sample totals include additional customers. Dark Mode scores `10 × 3 × 0.8 ÷ 5 = 4.8`. If the effort estimate doubles to 10, its score falls to 2.4 and Offline Play moves ahead.

- **Evidence.** Count a verified person once per requirement, even if they post several times. Anonymous messages contribute to message volume. Matching display names alone cannot establish identity.
- **Estimates.** People set impact from 1 to 3, confidence from 0% to 100% and effort above zero. Display AI suggestions separately.
- **Repeatability.** Leave incomplete entries unranked. Sort by the unrounded score, highest first, then by stable requirement ID. Save the inputs, formula version and reason for each change.

## Development, publication and privacy

**Closing a GitHub issue never publishes a release or sends a customer email.** The team makes a separate publication decision.

| Area | Expected behavior |
| --- | --- |
| Workspace access | Keep membership, roles, records, credentials and integrations separate for each product. Enforce the same access rules in searches, exports, API calls and background jobs. |
| Feedback imports | Preserve original content, source ID, available author, timestamp, source link and revisions. Replaying a source event must produce one inbox record. |
| GitHub synchronization | GitHub owns issue state and milestone details. FeedTrace owns roadmap stages, targets and publication. Ignore stale updates, check an existing link before retrying creation and exclude linked development tasks from feedback imports. |
| Public pages | Publish only selected titles, summaries, stages and release details. Keep quotes, contact information, scores and planning notes private. Sharing a plan sends no release emails. |
| Customer notifications | After publication, check that the contributor supported a released item, verified their address and still wants updates. Combine relevant links into one email per person, workspace and release. Include an unsubscribe option and keep a private delivery record. |

The **analytics dashboard** will let teams filter by date, source and release. It will show message volume, distinct supporters, new requirements over time, linked issue completion and published improvements separately. For example, four closed issues out of four can still mean zero published improvements.

## Proposed architecture

The first version uses one web application, a database and a background worker. The inbox can save feedback immediately while the worker processes slower AI and integration jobs.

| Component | Proposed technology | Responsibility |
| --- | --- | --- |
| Web interface | React and TypeScript | Forms, inbox, review screens, roadmap, analytics and public updates |
| Application and REST API | Python and FastAPI | Permissions, validation, evidence links, scores and release approvals |
| Storage | PostgreSQL with pgvector | Original messages, versions, decisions and similarity searches |
| AI and background jobs | Language and embedding models, Python worker | Extract requests, compare meaning, synchronize providers and deliver emails |
| Build and deployment | Docker, GitHub Actions and a cloud host | Run automated checks, deploy versioned builds and monitor failures |

## Planned REST API

Integration developers will use the workspace prefix `/api/v1/workspaces/{workspaceId}`. Each private operation checks the caller's membership and permissions. Public form submission will use a separate route that grants no access to the inbox.

<details>
<summary>View proposed operations and a sample feedback request</summary>

| Method | Path after the workspace prefix | Purpose |
| --- | --- | --- |
| POST | `/feedback` | Submit feedback and return its ID and analysis state |
| GET | `/feedback`, `/feedback/{id}` | Search messages or retrieve an original record |
| GET | `/requirements`, `/requirements/{id}` | List requirements or inspect permitted evidence and history |
| POST | `/requirements` | Create a draft for review |
| PATCH | `/requirements/{id}` | Edit a draft with a version check |
| POST | `/requirements/{id}/decisions` | Record a manager's approval or rejection |
| POST | `/releases/{id}/publish` | Confirm an authorized release once |

Example request with authentication omitted for clarity

```http
POST /api/v1/workspaces/w7/feedback HTTP/1.1
Content-Type: application/json
Idempotency-Key: form-782

{"text":"Please add a night theme. Can I also listen offline?"}
```

Expected response · `201 Created`

```json
{"id":"F17","analysis":"pending"}
```

Retrying the same request with the same key should return the existing record. A different workspace must never be able to retrieve it.

</details>

## Delivery plan

The five phases describe the customer's journey through the product. The team plans to build that journey across **two implementation sprints** following Sprint 0.

| Sprint | Dates | Planned result | Stories | Story points | Feature hours |
| --- | --- | --- | ---: | ---: | ---: |
| **0 · Planning** | 16 Nov – 24 Dec 2026 | Agree on personas, the story map, acceptance criteria, estimates and dependencies | — | — | — |
| **1 · Core workflow** | 4 Jan – 20 Feb 2027 | Deploy a hosted form, inbox, AI suggestions, human review, scoring and a basic roadmap. Verify access to external sources. | 28 | 66 | 170 |
| **2 · Completion and validation** | 1–20 Mar 2027 | Finish imports, widget, corrections, GitHub sync, public pages, notifications, analytics and APIs. Test and demonstrate the full journey. | 37 | 78 | 230 |
| **Total feature estimates** | | | **65** | **144** | **400** |

These are draft estimates from the five story charts. Sprint 1 accounts for **42.5% of estimated feature hours**. The team will compare the plan with accepted work over 23 active days and reassess the heavier second sprint at the 27 January checkpoint.

<details>
<summary>Explore the 12 epics and 65 chart stories with sprint estimates</summary>

The chart expands 40 original work packages into 65 smaller stories. Each story appears once below. The two views describe the same scope, so their estimates should never be added together.

| Epic | Scope | Original work packages |
| --- | --- | --- |
| E01 | Authentication and workspace management | US01, US02 |
| E02 | Feedback form management | US03, US04, US05, US28, US34 |
| E03 | Multi-source feedback integration | US16, US17, US18 |
| E04 | Unified feedback management | US06, US35 |
| E05 | AI requirement extraction | US07, US08 |
| E06 | Semantic clustering | US09, US19 |
| E07 | Requirement review and traceability | US10, US11, US20, US21, US22 |
| E08 | Explainable prioritization | US12, US13, US36 |
| E09 | Product roadmap management | US14, US15, US23 |
| E10 | GitHub development synchronization | US24, US25, US26, US27 |
| E11 | Analytics and public communication | US29, US30, US31, US37, US38 |
| E12 | Release notifications and interoperability | US32, US33, US39, US40 |

**Reading the chart** — P1 is critical, P2 is high and P3 is standard. SP means story points. Hours are estimated person-hours. The work package ID links each chart story to its epic above.

**1. Feedback acquisition** · 43 SP · 122 hours

| Story | User goal | Package | Priority | Sprint | SP | Hours |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 1.1 | Private workspace | US01 | P1 | 1 | 5 | 12 |
| 1.2 | Team permissions | US02 | P1 | 1 | 3 | 8 |
| 1.3 | Form fields and rules | US03 | P2 | 1 | 3 | 10 |
| 1.4 | Hosted form link | US04 | P2 | 1 | 2 | 6 |
| 1.5 | Submit feedback | US05 | P1 | 1 | 3 | 8 |
| 1.6 | Original messages | US06 | P1 | 1 | 3 | 10 |
| 1.7 | Source permissions | US16 | P1 | 1 | 5 | 16 |
| 1.8 | GitHub feedback | US17 | P1 | 2 | 3 | 8 |
| 1.9 | Discord feedback | US18 | P1 | 2 | 5 | 10 |
| 1.10 | Release email choice | US28 | P1 | 2 | 3 | 8 |
| 1.11 | Website widget | US34 | P3 | 2 | 3 | 12 |
| 1.12 | Find feedback | US35 | P3 | 2 | 2 | 6 |
| 1.13 | Feedback API | US39 | P3 | 2 | 3 | 8 |

**2. AI feedback intelligence** · 28 SP · 69 hours

| Story | User goal | Package | Priority | Sprint | SP | Hours |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 2.1 | Find the need | US07 | P1 | 1 | 3 | 7 |
| 2.2 | Separate two requests | US07 | P1 | 1 | 3 | 7 |
| 2.3 | Keep praise separate | US07 | P2 | 1 | 1 | 3 |
| 2.4 | Check the exact words | US07 | P1 | 1 | 2 | 4 |
| 2.5 | Retry an analysis | US07 | P2 | 1 | 2 | 4 |
| 2.6 | Label each need | US08 | P2 | 1 | 2 | 4 |
| 2.7 | Flag unclear feedback | US08 | P2 | 1 | 1 | 2 |
| 2.8 | Group similar requests | US09 | P1 | 1 | 3 | 6 |
| 2.9 | Keep needs distinct | US09 | P1 | 1 | 2 | 4 |
| 2.10 | Explain a match | US09 | P2 | 1 | 2 | 4 |
| 2.11 | Link a new request | US19 | P1 | 2 | 3 | 9 |
| 2.12 | Review a doubtful match | US19 | P1 | 2 | 2 | 7 |
| 2.13 | Spot a new topic | US19 | P2 | 2 | 2 | 8 |

**3. Requirement management and prioritization** · 29 SP · 71 hours

| Story | User goal | Package | Priority | Sprint | SP | Hours |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 3.1 | Read an AI draft | US10 | P2 | 1 | 2 | 5 |
| 3.2 | Check the suggested test | US10 | P2 | 1 | 1 | 3 |
| 3.3 | Correct a draft | US11 | P1 | 1 | 2 | 5 |
| 3.4 | Approve a requirement | US11 | P1 | 1 | 2 | 4 |
| 3.5 | Reject a draft | US11 | P1 | 1 | 1 | 3 |
| 3.6 | Count unique supporters | US12 | P2 | 1 | 3 | 6 |
| 3.7 | Set human estimates | US13 | P2 | 1 | 2 | 4 |
| 3.8 | Compare priority scores | US13 | P2 | 1 | 3 | 5 |
| 3.9 | Merge duplicates | US20 | P2 | 2 | 3 | 9 |
| 3.10 | Split a mixed request | US21 | P2 | 2 | 3 | 9 |
| 3.11 | Check a feedback move | US22 | P2 | 2 | 2 | 6 |
| 3.12 | Explain a rank change | US36 | P3 | 2 | 2 | 5 |
| 3.13 | Edit from a planning tool | US40 | P3 | 2 | 3 | 7 |

**4. Product roadmap and development** · 21 SP · 72 hours

| Story | User goal | Package | Priority | Sprint | SP | Hours |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 4.1 | Add approved work | US14 | P1 | 1 | 2 | 8 |
| 4.2 | Trace a priority | US14 | P1 | 1 | 1 | 4 |
| 4.3 | Move a roadmap card | US15 | P2 | 1 | 2 | 8 |
| 4.4 | Set a release target | US23 | P1 | 2 | 1 | 4 |
| 4.5 | Filter the roadmap | US23 | P1 | 2 | 1 | 4 |
| 4.6 | Change the target | US23 | P1 | 2 | 1 | 4 |
| 4.7 | Link an existing issue | US24 | P1 | 2 | 3 | 10 |
| 4.8 | Preview a GitHub issue | US25 | P1 | 2 | 2 | 6 |
| 4.9 | Create one issue | US25 | P1 | 2 | 3 | 10 |
| 4.10 | Track reopened work | US26 | P1 | 2 | 2 | 6 |
| 4.11 | Link a milestone | US27 | P3 | 2 | 1 | 3 |
| 4.12 | Check a milestone link | US27 | P3 | 2 | 1 | 3 |
| 4.13 | Wait for a real release | US26 | P1 | 2 | 1 | 2 |

**5. Release and communication** · 23 SP · 66 hours

| Story | User goal | Package | Priority | Sprint | SP | Hours |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 5.1 | Share a roadmap card | US29 | P1 | 2 | 2 | 4 |
| 5.2 | Withdraw a public plan | US29 | P1 | 2 | 1 | 2 |
| 5.3 | Preview release notes | US30 | P1 | 2 | 2 | 4 |
| 5.4 | Approve and publish | US30 | P1 | 2 | 3 | 6 |
| 5.5 | See what shipped | US31 | P3 | 2 | 2 | 4 |
| 5.6 | Check who qualifies | US32 | P1 | 2 | 2 | 4 |
| 5.7 | Trace an alert | US32 | P1 | 2 | 1 | 2 |
| 5.8 | Receive one email | US33 | P1 | 2 | 2 | 5 |
| 5.9 | Stop a pending email | US33 | P1 | 2 | 1 | 3 |
| 5.10 | Retry a failed email | US33 | P1 | 2 | 2 | 8 |
| 5.11 | Compare demand | US37 | P3 | 2 | 2 | 9 |
| 5.12 | Track new needs | US37 | P3 | 2 | 1 | 6 |
| 5.13 | Check release progress | US38 | P3 | 2 | 2 | 9 |

</details>

<details>
<summary>How to read the estimates and track progress</summary>

- **SP** measures relative size and uncertainty. Use the story points of accepted stories to track sprint velocity.
- **ET** is estimated effort in person-hours. **W** is the time weight, calculated as ET divided by 8. A 12-hour story has a weight of 1.5. The 400 feature hours total 50 time points.
- **S** is the sprint number. The separate product priority score ranks customer requests inside FeedTrace.
- **Team time** includes 40 hours for planning plus 30 hours of shared work in Sprint 1 and 40 in Sprint 2. Together with feature work, the draft budget is 510 person-hours.
- **Progress** counts accepted stories only. Plot remaining story points against active days. Estimate the time left by dividing remaining points by the average points accepted per active day. Wait for completed work before making a forecast.

</details>

## Team

[FeedTrace](https://github.com/FeedTrace) is a Software Engineering team project. [Rupesh (@MR7star)](https://github.com/MR7star) set up the repository and contributed the initial project documentation. See the [contributor history](https://github.com/FeedTrace/FeedTrace/graphs/contributors) for work recorded in GitHub.

### Proposed team responsibilities

| Area | Responsibilities | What a teammate checks |
| --- | --- | --- |
| Feedback collection | Workspace access, forms, widget and inbox | A teammate from another workspace cannot read the message. |
| AI analysis | Extract requests, suggest matches and test the model | Dark mode and a brightness slider stay separate. |
| Product planning | Review requirements, preserve evidence, calculate scores and manage the roadmap | A roadmap card leads back to the original customer messages. |
| Integrations and deployment | Connect GitHub and Discord, automate builds and monitor the cloud deployment | Retrying a failed import or issue creation leaves one record. |
| Releases and analytics | Manage public updates, email preferences, delivery and reporting | Only eligible contributors hear about a release, and each receives one email. |

The team plans to record story owners in OpenProject. Everyone shares testing, peer review and the final demonstration.

## Working on FeedTrace

To review the plan locally, clone this repository and open `README.md` in a Markdown viewer.

```bash
git clone https://github.com/FeedTrace/FeedTrace.git
cd FeedTrace
```

For a contribution, choose a story from the team’s OpenProject board, create a focused branch and open a pull request that references the story ID. Describe the user-visible change, how to verify it and any effect on customer data. Record scope changes and the reason in OpenProject.

### Definition of done

- Each acceptance criterion has a passing test or a reproducible demonstration.
- Changed logic has unit tests for the normal case and a relevant failure or boundary case. Integration tests cover affected services and data access.
- A teammate has reviewed the change, automated checks pass and the team has verified any AI-assisted work.
- The shared build, documentation and corresponding work package reflect the change.

### What the final demo must prove

Start with Meera's message and follow both requests. Publish only Dark Mode. Verify that Meera receives one relevant email, an unsubscribed supporter receives none and a repeated publication request sends no duplicate. Then trace the public improvement back to its original evidence as an authorized teammate. Repeat the lookup as a public visitor and as a member of another workspace to confirm that the private evidence stays private.
