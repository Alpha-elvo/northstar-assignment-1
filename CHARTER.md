# Northstar Sprint — Team Charter & Task Board
**Client:** Northstar Retail Co. · **Engagement:** Support Deflection MVP · **Duration:** 5 days
**Pod size:** 4–5 people

> **This is Assignment 1.** Maps to the rubric as: Section 3 (Charter rules) → *clarity/specificity of team norms, 25%*. Section 4 (task board) → *task breakdown granularity, 50%* — every task below is already ≤4hrs; if you add tasks, split anything bigger before it goes on the board. *Tool setup correctness, 25%* is on you: actually create the repo/space and populate the board tool (not just this doc) before calling Assignment 1 done — see "Tool setup checklist" at the bottom.

---

## 1. Product Decision (locked Day 1)

**Approach chosen:** Rules-based decision-tree assistant (chatbot-style UI), not free-text NLP/LLM.

**Why this beats the alternatives for a 1-week MVP:**
- A dashboard-only approach doesn't reduce ticket *volume* as directly — customers still have to know it exists and go find it. A decision tree can be embedded at the point of contact (order confirmation email, help widget) and *intercepts* the ticket.
- A backend auto-tagging script is valuable but doesn't "resolve" anything the customer sees — it just triages for humans. It's a good Phase 2, not the fastest path to a demoable deflection story.
- A decision tree is deterministic, testable in a week, needs no model training/eval cycle, and is trivial to hand off to a non-technical Northstar team (edit JSON/config, not prompts or models).

**Ticket types covered (≥2 required):** Order status ✅, Returns & Refunds ✅. Stock availability stretch goal if time allows.

---

## 2. Roles (assign real names before Day 1 PM workshop)

| Role | Responsibility |
|---|---|
| Pod Lead / PM | Owns board hygiene, runs standups, owns Charter enforcement & escalation |
| Builder 1 (Frontend/Flow) | Decision-tree UI, conversation flow logic |
| Builder 2 (Data/Backend) | Mock order/return data model, lookup logic, deflection logging |
| Design/UX | Conversation copy, flow mapping, edge-case handling, go-live note |
| QA/Docs (or shared if 4-person pod) | Test flows end-to-end, own audit log integrity, write handoff doc |

---

## 3. Non-Negotiable Rules (from client brief — binding on this pod)

1. **No task > 4 hours.** If it is, split it until the Definition of Done is one checkable sentence.
2. **Commit/edit format:** `<type>: <what changed> — <why it matters>`
   - Types: `feat`, `fix`, `data`, `docs`, `test`, `chore`
   - ❌ Not acceptable: `wip`, `updates`, `stuff`, `fixes`
   - ✅ Example: `feat: add order-status lookup flow — covers ticket type 1, unblocks demo path A`
3. **Board status moves same-day as the work.** No batching updates at week's end.
4. **Escalation trigger:** zero visible activity (no commit, no board move) for 2+ consecutive days → Pod Lead pings the person directly same-day, logs it in the Day 4 checkpoint notes, and reassigns the task if no response within 24h.
5. **Branch naming:** `<type>/<task-id>-<short-desc>` e.g. `feat/T04-return-eligibility-check`

---

## 4. Task Board — Day 1 (10+ tasks, each ≤4 hrs)

| ID | Task | Owner | Priority | Definition of Done |
|---|---|---|---|---|
| T01 | Draft 5 mock order records (varied statuses: processing/shipped/delivered/delayed) | Builder 2 | P0 | JSON file with 5 orders, each with order_id, status, ship_date, carrier, tracking_url exists and is committed |
| T02 | Draft return-eligibility rules (window, condition, category exclusions) | Design/UX | P0 | Written rules doc: 1 page, covers ≥3 return reasons, reviewed by Pod Lead |
| T03 | Build order-status lookup UI (enter order # → show status timeline) | Builder 1 | P0 | Customer can enter any of the 5 mock order IDs and see correct status rendered, no console errors |
| T04 | Build return-eligibility decision-tree flow | Builder 1 | P0 | Customer can select order → reason → get eligible/not-eligible outcome matching T02 rules |
| T05 | Wire mock data (T01) into order-status flow (T03) | Builder 2 | P0 | All 5 mock orders return correct, distinct results in the live UI |
| T06 | Write conversation copy for both flows (tone, error states, fallback-to-human) | Design/UX | P1 | All UI strings reviewed, no lorem ipsum, matches Northstar brand voice doc |
| T07 | Add "deflection log" — records every auto-resolved interaction | Builder 2 | P1 | Each completed flow writes one entry (timestamp, ticket type, outcome) visible in a log panel |
| T08 | End-to-end test pass: both flows, all edge cases (invalid order #, expired return window) | QA/Docs | P1 | Test checklist of ≥8 cases run, results logged, bugs filed as new board tasks |
| T09 | Fix bugs surfaced in T08 | Builder 1 + Builder 2 | P1 | All P0 bugs from T08 closed; P1 bugs triaged with owner assigned |
| T10 | Draft go-live readiness note (what works / known-broken / handoff steps) | Design/UX + Pod Lead | P0 | 1-page doc complete, reviewed by full pod before Day 5 submission |
| T11 | Set up and populate audit log (commit + board timestamp export) | QA/Docs | P0 | Audit log template filled from real activity, exportable as CSV by Day 5 |
| T12 | Day 4 checkpoint: pull commit history, check contribution balance, flag gaps | Pod Lead | P0 | Checkpoint snapshot posted to board with any escalations noted |

*(12 tasks listed — exceeds the 10+ minimum. Split further if any owner's total exceeds ~1.5 days of work.)*

---

## 5. Definition of Done — pod-wide standard
A task is Done only when: the change is committed with a compliant message, linked to its task ID, the board column is updated same-day, and (if it changes user-facing behavior) it's been clicked through once by someone other than the author.

---

## 6. Tool setup checklist (satisfies "Tool setup correctness," 25%)
- [ ] Repo or workspace created (GitHub repo / Notion space / shared Drive) with all pod members added as collaborators
- [ ] Board tool set up (GitHub Projects, Trello, Linear, Notion) with all 12 tasks entered — not just listed in this doc
- [ ] Each task has: owner assigned, priority set, Definition of Done copied in as a single checkable sentence
- [ ] Branch protection / naming convention communicated to all members
- [ ] This Charter doc committed to the repo root (e.g. `CHARTER.md`) so it's the first thing anyone opening the repo sees

## 7. Signatures (required — this is what makes it a *signed* Charter)
By signing below, each member confirms they've read Sections 1–5 and agree to the escalation path in Section 3.4.

| Name | Role | Date | Signature/initials |
|---|---|---|---|
| | | | |
| | | | |
| | | | |
| | | | |
| | | | |

---

## 6. Communication & Conflict Resolution Norms

- **Primary channel:** [Slack/Discord/Teams — name it]. Async by default; a same-day reply is expected on anything tagged urgent.
- **Standup:** 10 min, start of each build day (Day 2–4). Each person states: what I finished, what I'm doing today, any blocker.
- **Deadlines:** task due-dates are the board's, not verbal. If you'll miss one, flag it in the channel and move the board card to "Blocked" *before* it's late, not after.
- **Conflict resolution:** disagreement on approach → raise it in standup, not a side channel. If unresolved in 10 min, Pod Lead makes the call and the team moves; revisit only if new information appears. Interpersonal issues go to Pod Lead first, then to the course/client contact if unresolved.
- **Decision rights:** Pod Lead breaks ties on process/scope; Design/UX owns copy and flow; Builders own implementation approach within the agreed flow.

## 7. Sign-off

By signing below, each member agrees to the rules in Sections 3, 6, and the task ownership recorded on the board as of Day 1.

| Name | Role | Signature / initials | Date |
|---|---|---|---|
| | Pod Lead | | |
| | Builder 1 | | |
| | Builder 2 | | |
| | Design/UX | | |
| | QA/Docs | | |
