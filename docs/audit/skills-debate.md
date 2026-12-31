# Skills Debate & Improvement Report: imo (`.agents/skills/`)

- **Report Path:** `docs/audit/skills-debate.md`
- **Reviewed Baseline:** `docs/imo-prd-v0.3.md`, `agent.md`, and the four skills in `.agents/skills/` (`escrow-payments-and-disputes`, `minor-guardian-and-child-safety`, `tutor-verification-and-profiles`, `booking-scheduling-and-lessons`)
- **Reviewers:** Product Manager, Skeptical Engineer, Context Engineer, AI Trust & Security Reviewer, Real User

---

## 1. Individual Reviewer Weaknesses

### 1.1 Product Manager
- **`booking-scheduling-and-lessons` (`F-17` Request-to-Book):** Treats Request-to-Book too casually alongside Instant Booking without emphasizing that per `docs/imo-prd-v0.3.md` (`F-17`), Request-to-Book is `Should Have` and should only be implemented if it does not delay core booking. Also under-specifies how a student's choice between **100% full refund** and **free rescheduling** works when a tutor never attends (`Edge Case #1` and Screen 11).
- **`escrow-payments-and-disputes` (`F-12` & `F-13`):** Mentions routine disputes and partial refunds (`[ASSUMPTION]`), but does not explicitly remind the agent to distinguish a routine payment/quality dispute (24-hour window, 3-business-day admin resolution SLA) from cancellation/no-show handling or from unresolved Open Question #3 (standardized dispute rubric).
- **`minor-guardian-and-child-safety` (`F-07` & `F-14`):** Captures guardian anti-spoofing and sexualization reporting well, but should keep explicit alignment with `docs/imo-prd-v0.3.md` that under-18 students require verified guardian approval for account activation and payment authorization, while leaving unconfirmed guardian OTP/consent details marked `[PENDING]` and triage targets marked `[ASSUMPTION]`.

### 1.2 Skeptical Engineer
- **`escrow-payments-and-disputes`:** "Reconciliation checks/status verification and safe state transitions" for missing webhooks and "idempotency keys/event deduplication" for duplicate webhooks are stated at a high level, but lack explicit guidance on **race ordering between payment webhooks and user/slot state** and **what happens when a webhook arrives before or after a redirect callback**, without inventing code or database schemas.
- **`booking-scheduling-and-lessons`:** A 10-minute temporary checkout slot lock (`[ASSUMPTION]`) is mentioned, but the skill does not state what happens when a lock **expires** while a student is still on Paystack or when a tutor's **availability changes/is removed** while a lock is held, nor how a paid slot conflict triggers an immediate refund rather than double-booking.
- **`tutor-verification-and-profiles`:** Does not address what happens if a tutor edits their rate below `₦1,000` or changes their verification document after initial approval—should listings require re-check or stay gated cleanly until valid?

### 1.3 Context Engineer
- **Cross-Skill Repetition of Context Loading:** All four skills repeat the exact same first instruction ("Read `agent.md` and `docs/imo-prd-v0.3.md`..."). While a pointer is helpful, long multi-section lists in every skill add token overhead when `agent.md` already maps the PRD.
- **Slight Overlap Between `booking-scheduling-and-lessons` and `escrow-payments-and-disputes`:** Both touch checkout/booking confirmation handoffs and no-show refund/reschedule outcomes. Each skill needs crisp boundaries so the agent knows where booking/slot/link state ends and escrow/commission/payout state begins.
- **Line Budget Check:** All four skills are currently well under 100 lines; tightening wording will keep them concise and readable while preserving every required section and rule.

### 1.4 AI Trust & Security Reviewer
- **`minor-guardian-and-child-safety`:** Strong on under-18 anti-spoofing, anti-recording, and immediate freeze/permanent ban for sexualization, but should explicitly require **role/ownership enforcement** on guardian/minor views and **zero exposure of private child/guardian/safety records** in general or non-admin responses.
- **`tutor-verification-and-profiles`:** Mentions restricting verification documents to authorized admins and NDPA retention (`[ASSUMPTION]`), but should also remind the agent to **never expose raw ID/Admission/NYSC document URLs or personal contact details to unauthenticated users or regular students/tutors**.
- **`escrow-payments-and-disputes`:** Mentions server-side payment/webhook verification and no hardcoded secrets, but should explicitly require **verifying payment authenticity and amount/currency (`₦`) server-side** before crediting escrow or releasing funds, and never trusting client-side "payment succeeded" flags alone.

### 1.5 Real User
- **User-Facing Clarity in `escrow-payments-and-disputes` and `booking-scheduling-and-lessons`:** In the examples and descriptions, terms like "orphaned-payment recovery," "idempotency keys," and "lock conflicts" are engineering-heavy. While `skill.md` is for coding agents, keeping the **user-facing outcome** clear (e.g., student sees clear status, is never double-charged, knows whether they got a refund or free reschedule, and sees a working Google Meet/Zoom link) helps build user-centered UI and copy aligned with the PRD.
- **`tutor-verification-and-profiles`:** Needs clear feedback wording/behavior when a tutor's document is rejected so the tutor knows *what* to fix and *where* to re-upload without guessing.

---

## 2. Disagreements & Agreed Improvements

### Disagreement 1: How Specific Should Technical Failure-Handling Be Without Inventing Stack/Schema Details?
- **Skeptical Engineer** argued that "idempotent handling" and "atomic availability checks" need explicit failure-mode steps (lock expiry during checkout, webhook vs. callback ordering, and refund-on-conflict when a paid slot collides).
- **Context Engineer** warned against turning `skill.md` into a code/schema specification or inventing unconfirmed Paystack/database mechanics.
- **Resolution:** Agree to add **concrete, technology-agnostic failure-handling steps** (lock expiry/re-check before payment finalization, server-side verification before state mutation, duplicate-event no-op safety, and immediate refund/conflict flagging on unresolvable slot collisions) while keeping `[PENDING]` / `[ASSUMPTION]` markers intact and writing zero code or database schemas.

### Disagreement 2: Should `Request-to-Book` (`F-17`) Be Emphasized as Secondary or Equal to `Instant Booking`?
- **Product Manager** noted PRD `F-17` explicitly states Request-to-Book is `Should Have` and should only be implemented if it does not delay core booking.
- **Real User** noted students and tutors still need clear status visibility if Request-to-Book is built later or alongside Instant Booking.
- **Resolution:** Keep **Instant Booking** as the primary MVP path in `booking-scheduling-and-lessons` and explicitly state that `Request-to-Book` (`Should Have`) must never delay or destabilize core Instant Booking.

### Disagreement 3: Are Any New Skills Needed?
- **All Five Reviewers** agreed: **No new skills are needed.** The four existing skills (`escrow-payments-and-disputes`, `minor-guardian-and-child-safety`, `tutor-verification-and-profiles`, `booking-scheduling-and-lessons`) cover all sensitive and complex PRD domains without bloat.

---

## 3. Decisions & Skill Update Plan

| Skill File | Update Needed? | Key Improvements Agreed |
| :--- | :--- | :--- |
| `.agents/skills/escrow-payments-and-disputes/skill.md` | **Yes (Revise)** | Strengthen server-side payment/amount verification (never trusting client success alone), clarify webhook-vs-callback ordering and duplicate-webhook no-op safety, distinguish 3-business-day routine disputes from Open Question #3, and keep user-facing charge/refund clarity. |
| `.agents/skills/booking-scheduling-and-lessons/skill.md` | **Yes (Revise)** | Add lock-expiry and re-check rules before finalizing payment, explicit refund/conflict handling if a rare double-booking race occurs, explicit `Should Have` guard on Request-to-Book (`F-17`), and clearer student refund vs. free-reschedule choice on tutor no-show. |
| `.agents/skills/minor-guardian-and-child-safety/skill.md` | **Yes (Revise)** | Reinforce strict role/ownership checks on minor, guardian, and urgent safety records, preserve `[PENDING]` on guardian verification mechanics and `[ASSUMPTION]` on triage timing, and keep zero-tolerance freeze/ban rules clear. |
| `.agents/skills/tutor-verification-and-profiles/skill.md` | **Yes (Revise)** | Add guidance on `₦1,000` minimum rate enforcement on edits, clear rejection reason display and re-upload flow on Screen 15, and strict admin-only access to uploaded ID/Admission/NYSC documents. |

---

## 4. Final Verdict

**VERDICT: APPROVED FOR REVISION (All 4 Skills Updated, Under 100 Lines Each, Zero New Skills, PRD and `agent.md` Untouched)**

All four existing skills are sharpened to handle payment dropouts, missing/duplicate webhooks, simultaneous booking race conditions, child safety, and tutor verification while preserving every confirmed PRD decision, `[ASSUMPTION]`, and `[PENDING]` marker.