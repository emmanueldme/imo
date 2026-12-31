1 Quote one line from your PRD that, if deleted, would force the agent to guess. What would it
guess? Under-18 accounts cannot approve themselves using the minor's email/phone; guardian approval and payment checkout require verified separate guardian credentials

reason:minor must not approve their account by their self they must have a guardian if they do it by their self it may force the agent to allow

2 Quote your user journey and your user flow. Explain the difference using your own app. Primary User Journey (Emotions, Expectations & Frustrations)

**Scenario:** A university student (Tunde) struggles to understand a course topic, uses **imo** to find and book a tutor, attends the online lesson, and confirms completion.

| Stage | Student Actions | Expectations | Emotions | Frustrations / Pain Points |
| :--- | :--- | :--- | :--- | :--- |
| **1. Trigger & Need** | Realizes he does not understand a newly taught topic ahead of an upcoming test; opens **imo** on his phone. | Hopes to find someone who understands his exact course quickly and affordably. | Anxious, overwhelmed, hopeful. | Worried he won't find anyone familiar with his specific school's syllabus within his ₦1,500 budget. |
| **2. Discovery & Search** | Searches by course code/subject and filters by institution, department, and price (₦1,000+). | Expects clear search results showing relevant tutors and transparent pricing. | Focused, curious. | Frustrated if search results feel cluttered or lack clear details on what each tutor actually teaches. |
| **3. Evaluation** | Opens a tutor’s profile, checks their verified status, institution/department, session length, rate, and availability. | Expects proof that the tutor is a legitimate student/graduate and clear session terms. | Cautious, evaluating. | Hesitant if credentials aren't clearly verified or if session duration vs. price is ambiguous. |
| **4. Booking & Escrow Payment** | Selects an available time slot (locking it for 10 minutes `[ASSUMPTION]`), proceeds to checkout, and pays in-app. | Expects fast payment confirmation and assurance that imo holds the funds safely until the lesson happens. | Relieved, reassured. | Annoyed if payment fails due to network lag or if someone else grabs the slot while he is paying. |
| **5. Attending the Lesson** | Opens the Lesson Details page at the scheduled time, clicks the tutor’s verified Google Meet/Zoom link, and joins the session. | Expects the link to be ready ahead of time, work immediately, and for the tutor to explain the topic clearly. | Engaged, attentive. | Frustrated if the link is missing/broken or if Nigerian mobile network drops temporarily mid-call. |
| **6. Completion Confirmation** | Returns to **imo** after the lesson and clicks "Confirm Lesson Delivered" (releasing payment to the tutor) or uses "Book Again" for follow-up topics. | Expects a simple one-tap confirmation, clear receipt of completion, and easy rebooking. | Satisfied, confident. | Would be frustrated if the confirmation button is hard to find or if reporting an incomplete lesson is complicated. |

---

### 2.4 Primary User Flow (Steps Only)

1. Student opens the **imo** web application.
2. Student signs in (or creates an account and verifies profile).
3. Student enters a subject or course code in the search bar and applies filters (institution, department, price, availability).
4. Student selects a tutor from the search results to view the Tutor Profile screen.
5. Student reviews the tutor's subjects, session length, rate, and open time slots.
6. Student clicks **Book Lesson**, selects a date and time slot on the Booking page (triggering a temporary slot reservation lock `[ASSUMPTION]`), and proceeds to Checkout.
7. *(Conditional — Under-18 Student only)*: System routes the booking to the verified Parent/Guardian Approval screen for review, consent confirmation, and payment authorization.
8. Student (or Parent/Guardian) completes payment in-app on the Checkout page.
9. System confirms the booking and holds the payment in escrow.
10. Tutor attaches a valid Google Meet or Zoom link to the booking prior to the session deadline `[ASSUMPTION]`.
11. At the scheduled lesson time, Student opens the Lesson Details page and clicks the tutor's meeting link.
12. Student and Tutor complete the online lesson on Google Meet or Zoom.
13. Student opens the Lesson Completion screen on **imo** and selects **Confirm Lesson Delivered** (or cancels/reschedules prior to the lesson, or raises a dispute/safety report if an issue occurred).
14. System marks the lesson as completed, deducts imo's 20% commission, and allocates 80% to the tutor's earnings balance for weekly Nigerian bank payout. 

different :The user journey explains the overall experience a student goes through on imo, from needing a tutor to completing a lesson. The user flow explains the actual steps the student follows to find a tutor, book a lesson, make payment and attend the lesson.


---
3 Pick one must have feature. Quote its done when condition. How would you check it is truly done?
The system must prevent two students from booking the same tutor's available time slot.

I would test this by making two students attempt to book the same tutor for the same time slot. The system should allow only one student to complete the booking and prevent the second student from booking that same slot.



4 Name two things you kept out of your PRD on purpose. Where does each one live instead, and
why? I kept the agent's general behaviour rules out of the PRD. They live in the root agent.md file because that file tells the AI agent how to work on the project and what rules to follow.
I kept detailed instructions for sensitive tasks out of the PRD. They live in the .agents/skills/ folder because each skill gives the agent specific instructions for handling a particular task

The main difference: The PRD explains what imo should do, agent.md explains how the AI agent should behave, and skills explain how to handle specific tasks.



5 Quote your migration rule and your Git rule from agent.md. What could go wrong for your users
without each one? Never delete existing files (including docs/imo-prd-v0.1.md, docs/imo-prd-v0.2.md, or migrations) or modify database schemas/migrations without explicit user approval—even if a PRD notes a file is superseded

Why it matters: This prevents the AI agent from making database changes without my permission. Without this rule, it could accidentally damage or affect existing data.

Git rule — agent.md, Layer Four:
Never stage, commit, or push secret keys, credentials, tokens, or .env files to Git or any remote.

Why it matters: This protects private information. Without this rule, secret keys and passwords could be exposed on GitHub.



6. Conflict Audit Finding & Ownership

Conflict: The PRD's supersession note says Supersedes docs/imo-prd-v0.2.md and docs/imo-prd-v0.1.md; file removal in repository requires explicit approval per agent.md, while agent.md requires explicit approval before deleting any file.

Current Owner: agent.md (Layer Four) owns the approval boundaries for file deletions and database changes.

Why: Saying that a product document has been superseded only explains its version history; it does not give the agent permission to delete it. Keeping deletion approval rules in agent.md prevents the agent from removing files on its own.

7. Skill Gating (Load When / Skip When) & Token Impact

Chosen Skill: .agents/skills/escrow-payments-and-disputes/skill.md

What Load When and Skip When do: Load When tells the agent to load the skill when working on checkout, escrow ledger states, 20%/80% commission or partial-refund calculations, 24-hour automatic release, weekly payouts, routine disputes, and payment or webhook failures. Skip When prevents the agent from loading payment and dispute rules when working on static UI or copy edits, search filtering, tutor verification, or urgent child-safety reports.

Token impact if removed: Without these rules, the agent might load unnecessary escrow and webhook instructions for every UI or profile task, wasting context tokens and increasing the chance of irrelevant changes. It might also fail to load those instructions when they are actually needed.

8. Non-Happy Path in the Sensitive Skill & User Walkthrough

Skill & Scenario: escrow-payments-and-disputes — network interruption during payment, missing Paystack webhook, and duplicate webhook notifications.

What the user sees: A student tries to pay ₦1,500 using an unreliable Nigerian mobile network, but the browser disconnects before the redirect is completed. Instead of showing a false "payment failed" message that could make the student pay twice, the UI displays a loading or verification state and prevents repeated clicks. Server-side verification checks the payment once, records a single escrow hold, ignores duplicate Paystack webhook retries without changing the balances, and shows one confirmed booking. If verification is not yet complete, the student sees a clear pending-verification message.

9. Why agent.md Lives in the Root Folder (Not docs/)

Placing agent.md in the repository root makes it easy for an agent to find because it serves as the main engineering contract when the agent opens the project. The docs/ folder is for product and audit documents such as docs/imo-prd-v0.3.md, docs/idea.md, and docs/audit/.

10. Tailor Shop Analogy

Customer's order: docs/imo-prd-v0.3.md — explains what imo is and who it serves, including ₦1,000+ lessons, guardian approval, verification, 20% commission, 15 screens, and edge cases.

Shop rules: agent.md — explains how the agent should work, including strict TypeScript, no unapproved file deletions or migrations, no pushing secrets, testing before marking work as done, and reading relevant skills.

One sewing recipe: .agents/skills/booking-scheduling-and-lessons/skill.md — provides the focused, step-by-step instructions for slot locking, race-condition recovery, cancellations, no-show refunds or reschedules, and validated Meet/Zoom links.

11. Decision Different from AI Suggestions

Decision: Kept the backend/database/ORM reconciliation explicitly [PENDING] and maintained agent.md as the authority for file-deletion approval, rather than allowing the PRD's "delete v0.1" note to automatically approve cleanup or choosing a backend stack without confirmation.

Why: Guessing the technology stack or automatically deleting files could create hidden inconsistencies and destructive changes before a human approves the P0 blockers.

12. Idea Note vs. Final PRD (v0.3) — Two Things That Changed

Explicit safeguarding & anti-spoofing rules: The original general tutoring concept was expanded to include separate guardian contact checks, anti-recording rules for under-18 users, and an urgent sexualization report workflow with immediate freeze/ban expectations to address child-safety risks.

Operational & failure-mode specificity: Added temporary checkout slot locking ([ASSUMPTION]), clear cancellation and no-show reschedule choices, partial-refund commission accounting ([ASSUMPTION]), and a separation of P0 launch blockers from open questions