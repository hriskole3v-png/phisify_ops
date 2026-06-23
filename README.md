# Phisify Ops

**Internal operations platform built for Phisify, a Web3 capital advisory firm.**

A single hub where the team runs the whole business: tracking deals through the acquisition pipeline, managing client project delivery, assigning and working tasks across the team, and watching KPIs. Built and shipped to production, used daily by the team.

> This is a private internal tool, so the source is not public. This repository is a case study with screenshots and a breakdown of how it was built.

---

## What it does

- **Acquisition pipeline** — tracks leads and deals through six stages from first contact to signed client, with owner assignment and per-person filtering.
- **Project delivery** — manages active client raises across a four-phase delivery model, with create and delete, health and progress tracking.
- **Team queue** — every team member's tasks across all projects. Admins assign work to specific people; each person sees their own queue; the whole team is viewable read-only.
- **Task lifecycle** — click any task to change its status, add threaded notes (with author and timestamp), and, for admins, cancel it. Tasks record who assigned them.
- **Scoreboard & overview** — aggregate KPIs, capital raised vs target, team load, and an alerts panel surfacing blockers and items awaiting the client.

---

## Screenshots

> Replace these with your actual screenshots. Put image files in a `/screenshots` folder in this repo and reference them here.

**Overview dashboard**
![Overview](screenshots/overview.png)

**Team queue with task assignment**
![Team Queue](screenshots/team-queue.png)

**Task detail with status and notes**
![Task Detail](screenshots/task-detail.png)

**Mobile**
![Mobile](screenshots/mobile.png)

---

## Tech stack

| Layer | Choice |
|-------|--------|
| Frontend | React + TypeScript + Vite |
| Styling | Tailwind CSS (custom design tokens) |
| Backend | Supabase — Postgres, Auth, Row Level Security |
| Hosting | Vercel (CI from GitHub) |

---

## Engineering highlights

**Role-based access, enforced not just hidden.** Admin status lives on the user's database record, not a client-side flag. Non-admins are locked to their own identity and work — they cannot assign tasks to others, switch personas, or delete projects. The guards are in the logic, not just the UI.

**Email-linked identity.** Each login is matched to a team-member record by email, so the app knows who you are on sign-in, defaults you to your own work, and shows your real name and role — without a separate user-profile join table to maintain.

**Optimistic updates with real error handling.** Every write updates the UI immediately, then persists to Postgres. If a write fails, the change is reverted and the user is told — no silent data loss, which matters for a tool the team relies on.

**Relational integrity.** Foreign keys tie tasks to projects and team members; deleting a project cascades to its tasks and clears any linked deal reference, so there are no orphaned records.

**Row Level Security.** Every table requires an authenticated session. As an internal shared tool, all team members share the same data behind a logged-in check — the right model for the use case, without over-engineering per-row permissions.

**Responsive.** The desktop layout collapses to a mobile drawer navigation and a decluttered top bar, so the team can check the dashboard from their phones.

---

## What I'd build next

- **Real-time sync** — Supabase subscriptions so one user's changes appear for others without a refresh.
- **Notifications** — a persistent notification surface for task assignment, beyond the in-session confirmation.
- **AWS migration** — re-platforming the backend to AWS (Cognito + RDS) as a deliberate infrastructure-learning exercise.

---

## Context

Built as the internal operating system for Phisify, where I'm co-founder and lead the technical and automation stack. The goal was to replace scattered spreadsheets and messages with one place the team actually runs the business from — designed, built, and shipped to production end to end.
