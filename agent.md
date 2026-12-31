# agent.md — imo

## Layer One: Project Summary & Context Map
**imo** is a mobile-first responsive web tutoring marketplace for secondary and tertiary students and tutors in Nigeria. This file governs coding-agent behavior and engineering rules; `docs/imo-prd-v0.3.md` owns all product requirements, features, business rules, assumptions, and edge cases.
- PRD (authoritative source of truth for product rules and scope): `docs/imo-prd-v0.3.md` (replaces `docs/imo-prd-v0.2.md` and supersedes `docs/imo-prd-v0.1.md`; any deletion requires explicit approval per Layer Four).
- Project idea notes: `docs/idea.md`.
- Audit & harmonisation record: `docs/audit/conflict-audit.md` (and `docs/audit/prd-debate.md` if present).

## Layer Two: Tech Stack, Commands & Folder Structure
- **Confirmed Stack & Versions:** Node.js (`[PENDING exact version]`), Next.js (`[PENDING exact version]`), TypeScript with `strict: true` (`[PENDING exact version]`), Tailwind CSS (`[PENDING exact version]`), Prisma ORM (`[PENDING exact version]`), PostgreSQL (`[PENDING exact version]`). Note: earlier PRD notes listed Supabase; backend/data stack reconciliation is `[PENDING]`—inspect `package.json`, `prisma/`, and existing config files before assuming runtime setup.
- **Approved Commands:** `npm run dev` (from `package.json`). Lint, typecheck, build, test, and Prisma commands are `[PENDING]` until confirmed in `package.json` and the workspace.
- **Folder Structure:** Inspect the repository first and follow existing paths; target layout includes `src/app/`, `src/components/`, `src/lib/`, `src/types/`, `prisma/`, `tests/` (`[PENDING runner]`), `.agents/skills/`, and `docs/`.

## Skills Directory and Activation Rules
- Read every relevant `skill.md` file before starting related implementation or edits; follow the skill's `Load When` / `Skip When` boundaries and `Done Checklist` without copying PRD prose or duplicating business rules here.
- `escrow-payments-and-disputes` (`.agents/skills/escrow-payments-and-disputes/skill.md`): Load for checkout, escrow states, 20% commission / 80% tutor share or partial-refund commission splits (`[ASSUMPTION]`), 24-hour auto-release, weekly Nigerian bank payout tracking, payment callback/webhook recovery, or routine payment/quality disputes.
- `minor-guardian-and-child-safety` (`.agents/skills/minor-guardian-and-child-safety/skill.md`): Load for under-18 Date of Birth checks, Guardian Approval screen and payment routing, minor anti-spoofing, guardian session visibility, contact masking, NDPA/anti-recording protections for minors, or urgent sexualization/misconduct reporting and account freeze/ban flows.
- `tutor-verification-and-profiles` (`.agents/skills/tutor-verification-and-profiles/skill.md`): Load for student/tutor profiles, `₦1,000+` pricing and custom session durations, manual admin verification of Student ID/Admission Letter/NYSC documents, search visibility gating, rejection feedback, or document resubmission.
- `booking-scheduling-and-lessons` (`.agents/skills/booking-scheduling-and-lessons/skill.md`): Load for tutor search and filtering, slot selection with temporary checkout locking (`[ASSUMPTION]`), optional Request-to-Book (`Should Have`), early/late cancellations, tutor no-show refund/reschedule choices, 1-click rebooking, or validated Google Meet/Zoom link entry and pre-session deadlines (`[ASSUMPTION]`).

## Layer Three: Coding Conventions, Architecture & Security
- **Conventions & Naming:** Enable and preserve TypeScript `strict: true` without unapproved `any`; use `PascalCase` for components/types, `camelCase` for functions/variables/hooks, `kebab-case` for file names, and `UPPER_SNAKE_CASE` for constants.
- **Separation of Concerns:** Keep UI components focused on presentation and input state; place domain logic, validation, and state transitions in `src/lib/` according to `docs/imo-prd-v0.3.md`; isolate data access behind `src/lib/` rather than querying databases directly inside UI components.
- **Security & Secrets:** Never hardcode secrets or commit `.env` files; enforce server-side verification for payment webhooks/callbacks and idempotent handling on flaky networks; restrict verification documents, minor/guardian records, and admin actions behind authentication, role, and ownership checks; keep pre-booking contact details masked per `docs/imo-prd-v0.3.md`.

## Layer Four: Boundaries & Hard Constraints
- **Ask Before Deleting Files or Changing Database:** Never delete existing files (including `docs/imo-prd-v0.1.md`, `docs/imo-prd-v0.2.md`, or migrations) or modify database schemas/migrations without explicit user approval—even if a PRD notes a file is superseded.
- **Never Push Secret Keys:** Never stage, commit, or push secret keys, credentials, tokens, or `.env` files to Git or any remote.
- **Never Invent Features Outside the PRD:** Do not add unrequested features, screens, roles, AI behavior, or business policies beyond `docs/imo-prd-v0.3.md`; ask or flag `[PENDING]`/`[ASSUMPTION]` when unclear.
- **Run Tests Before Claiming Done:** Run all confirmed test, lint, typecheck, and build commands and verify they pass before claiming completion; explicitly report any `[PENDING]` or unexecuted checks.

## Layer Five: Workflow, Definition of Done & Reporting
- **Workflow Loop:** (1) Read context (`agent.md`, relevant `.agents/skills/*/skill.md`, `docs/imo-prd-v0.3.md`, `docs/idea.md`, and relevant repo files). (2) Plan affected files, edge cases, and checks before editing. (3) Build piece by piece in small, testable increments. (4) Verify with available commands and diff inspection. (5) Report results clearly.
- **Definition of Done:** Requested PRD behavior is implemented cleanly under strict TypeScript; relevant skill checklists and no unapproved file deletions or schema edits occurred; no secrets were exposed; confirmed checks pass or `[PENDING]` items are explicitly stated.
- **Reporting & Self-Updates:** Report files changed, commands run and their outcomes, remaining `[PENDING]` items or blockers, and any questions; update `agent.md` when confirmed versions, commands, repository paths, or `.agents/skills/` entries change and state that update in the report.