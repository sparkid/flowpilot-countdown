# FlowPilot v1.0 — Execution & Countdown Plan

## 1. What's Keeping Me Busy This Month
* **Building FlowPilot v1.0 (Primary Focus ~70%):** Architecting and shipping the core workflow engine, cron/webhook triggers, third-party connectors, web dashboard, and execution monitoring.
* **Client Check-ins & Code Reviews (~20%):** Attending scheduled syncs, unblocking teammates via PR reviews, and maintaining baseline engineering velocity on shared repositories.
* **Personal Learning in Orchestration & Observability (~10%):** Studying durable execution patterns, retry state machines, and structured telemetry to apply directly to FlowPilot's runtime.

---

## 2. The One Deadline
* **Target Milestone:** **FlowPilot v1.0 Production Release**
* **Deadline Date:** **Monday, December 21, 2026 (T-0)**
* **Days Remaining:** **24 days remaining** (Today is **Friday, November 27, 2026**, which is **Day 1 of 25** inclusive).
* **Why This Matters Most:** Downstream client demos, onboarding schedules, and personal learning milestones all anchor directly to a working v1.0 release. Because FlowPilot spans five interdependent subsystems—engine, triggers, integrations, dashboard, and monitoring—any single subsystem can slip quietly without strict T-minus checkpoints.

---

## 3. Backward Plan, Weekly Focus & Risk Buffer

### Backward Milestone Schedule
| T-minus | Date | Milestone | Definition of Done |
| :--- | :--- | :--- | :--- |
| **T-24** | Fri, Nov 27, 2026 | Scope & architecture | 3 core automations chosen, stack locked, repo + CI running |
| **T-21** | Mon, Nov 30, 2026 | Core engine | Workflow runner, cron & webhook triggers, task queue with retries |
| **T-14** | Mon, Dec 7, 2026 | Integrations | Slack, email, Google Sheets connectors; auth & secrets |
| **T-10** | Fri, Dec 11, 2026 | Dashboard & monitoring | Web UI to build/run flows, execution logs, failure alerts |
| **T-7** | Mon, Dec 14, 2026 | Feature freeze & testing | Unit, integration, E2E green; bug bash done |
| **T-3** | Fri, Dec 18, 2026 | Docs & staging | README + user guide, staging deploy, demo video, release notes |
| **T-0** | Mon, Dec 21, 2026 | v1.0 production release | Production deploy, live demo delivered |

### Weekly Focus
* **Week 1 (Nov 27 – Dec 3) — Foundation:** Lock architecture, stand up CI, and complete the deterministic workflow runner, cron/webhook triggers, and retry-capable task queue.
* **Week 2 (Dec 4 – Dec 10) — Breadth:** Build and authenticate the Slack, email, and Google Sheets connectors, then wire up the dashboard UI, logs, and failure alerts.
* **Week 3 (Dec 11 – Dec 17) — Quality:** Finish UI monitoring polish, hit hard feature freeze at **T-7 (Mon, Dec 14)**, and drive unit, integration, and E2E suites to green via a focused bug bash.
* **Final Days (Dec 18 – Dec 21) — Buffer + Ship:** Finalize documentation, verify staging deployment, record the demo walkthrough, absorb unexpected regressions in the 3-day buffer, and ship v1.0 on Monday, Dec 21.

### Risk & Scope Rule
* **3-Day Buffer Window:** The 3 calendar days between **T-3 (Fri, Dec 18)** and **T-0 (Mon, Dec 21)** are reserved strictly for release hardening, deployment verification, and unexpected bug fixes—no new feature work.
* **Slippage Protocol:** If any milestone slips by **more than 1 day**, **cut scope immediately—never move the December 21 deadline**. First item on the chopping block: drop the third connector (**Google Sheets**) and ship v1.0 with Slack and email only.

---

## 4. Countdown Lock Screen Design
* **Visual Language & Palette:** Built on a near-black navy vertical gradient (`#0A0D14` → `#101624`) styled like a minimalist developer CLI dashboard. High-contrast white typography pairs with terminal green (`#3DDC97`) for active progress/commands and electric blue (`#58A6FF`) for structural metadata and upcoming targets.
* **Phone Lock Screen (`1179×2556`):** Reserves the top ~35% as unobstructed negative space so native iOS/Android lock-screen clocks and widgets never collide with UI elements. Below the fold sits the CLI prompt (`$ flowpilot --countdown`), a dominant `24` day counter, `DAYS TO SHIP` badge, release subtitle (`FlowPilot v1.0 · Mon, Dec 21, 2026`), a 4% progress bar marked with 7 milestone ticks (`DAY 1/25`), a bordered `> NOW` focus card (`Scope & architecture` / `next: Core engine in 3d`), a compact 7-step vertical timeline, and the bottom prompt: *"What moves FlowPilot forward today?"*
* **Desktop Lock Screen (`1920×1080`):** Uses an asymmetric two-column terminal grid. The left column anchors the CLI header, `24` counter, 4% milestone progress bar, and `> NOW` active task card; the right column displays the full `// BACKWARD PLAN` timeline with T-minus markers, dates, and definitions of done; the reflection prompt anchors the bottom.

---

## 5. Daily Reminders (`reminders.ics`)
* **Milestone Checkpoints (7 All-Day Events):** Each milestone is scheduled on its exact target date (`T-24` through `T-0`) titled `FlowPilot T-N: <Milestone>`, populated with its Definition of Done in the event description, and paired with an evening-before reminder (`TRIGGER:-PT15H`).
* **Daily Stand-Up Ritual:** A recurring 15-minute calendar block every day from **09:00 to 09:15** (`FREQ=DAILY;UNTIL=20261221T235959`) titled `"FlowPilot stand-up: what moves v1.0 forward today?"` with a zero-offset alert (`TRIGGER:PT0S`) to force daily scope triage.

---

## 6. Reflection
Having 24 days to ship FlowPilot v1.0 feels comfortable on paper, almost like there is plenty of room to explore edge cases and polish details. However, realizing there are only 17 days until feature freeze at T-7 (Monday, December 14) immediately reframes the schedule as urgent and leaves zero room for silent drift. Placing this countdown directly on both my phone and desktop lock screens keeps that T-7 freeze and today's active milestone visible dozens of times a day, turning passive screen checks into deliberate execution prompts.