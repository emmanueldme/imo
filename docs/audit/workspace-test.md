1 What is this project?
imo is a planned mobile-first responsive web tutoring marketplace for Nigerian secondary/tertiary students and verified tutors: search by subject/course code, book affordable lessons (₦1,000+), pay into escrow released after delivery, with a 20% platform commission, guardian approval for under-18 users, and weekly tutor bank payouts.
The workspace currently contains only planning docs (agent.md, docs/idea.md, and PRD v0.3) — no application code yet.

2 Can you build this completely right now? If not, what is missing? o — not a complete, production-ready build. The workspace has only documentation: no package.json, src/, database schema, migrations, tests, or confirmed versions/commands (agent.md:10-12).
Missing blockers:
- Payment gateway, legal escrow holding, fees, and weekly bank payouts
- Supabase vs PostgreSQL/Prisma decision
- Guardian OTP/consent mechanism
- Document checks/retention, cancellation cutoffs/refund splits, dispute rubric (docs/imo-prd-v0.3.md.md:236-244)
- Referenced .agents/skills/ files, wireframes, provider accounts, test/lint/build commands, and deployment environment
I can build a local MVP with simulated payments and explicit assumptions once you confirm the stack and allow those defaults.
