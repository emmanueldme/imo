# Adversarial PRD Audit Debate: imo (v0.1 → v0.2)

**File Path:** `docs/audit/prd-debate.md`  
**Audit Target:** `imo-prd-v0.1.md`  
**Panel:** Tunde Adeyemi (Payments), Ngozi Okafor (Trust & Safety), Sola Bello (Frontend/UX), Kemi Lawal (Growth & Ops)

---

## Round 1: Layer 1 & Layer 2 (Goals, Personas & User Flow Gaps)

**Kemi Lawal (Growth & Ops):**  
> Quote from PRD (Layer 1, Section 1.3): `"Transaction & Delivery Volume | 50 successfully completed lessons | Total paid sessions marked as completed"`  
> Quote from PRD (Layer 1, Section 1.3): `"Student Retention & Repeat Usage | At least 30% repeat booking rate"`

Look at the math here—it's disconnected. We want 100 registered students and 50 completed lessons, yet we also demand a 30% repeat booking rate. If 30 students book twice, that's 60 lessons right there, meaning the other 70 registered students do zero lessons. Even worse, look at our user flow:  
> Quote from PRD (Layer 2, Section 2.4): `"10. Tutor attaches the Google Meet or Zoom link to the booking."`

Why is the tutor only attaching the meeting link *after* the student pays, with zero deadline? If a student books a session starting in 30 minutes and the tutor hasn't pasted a link, the student panics and cancels.

**Sola Bello (Frontend/UX):**  
> Quote from PRD (Layer 2, Section 2.4): `"10. Tutor attaches the Google Meet or Zoom link to the booking."`

Kemi's focus on metrics misses the real UI failure in Step 10. Look at the Screen Inventory too:  
> Quote from PRD (Layer 3, Section 3.4): `"10 | Lesson Details Page | Student, Guardian, Tutor | View scheduled date/time, topic notes, escrow status, and meeting link (tutor pastes Google Meet/Zoom link; student/guardian launches it)."`

There is no validation on that input field, no timestamp showing *when* the link was added, and no default link option on the Tutor Profile so repeat tutors don't have to paste a link manually for every single ₦1,000 lesson! On mobile web, forcing a tutor to jump between the Google Meet app and imo for every single booking will cause missed deadlines.

**Tunde Adeyemi (Payments):**  
> Quote from PRD (Layer 2, Section 2.4): `"8. Student (or Parent/Guardian) completes payment in-app on the Checkout page."`  
> Quote from PRD (Layer 2, Section 2.4): `"9. System confirms the booking and holds the payment in escrow."`

Both of you are overlooking a financial race condition in Steps 8 and 9. If two students click "Book Lesson" on the same 4:00 PM slot at the same time, and both reach the Paystack Checkout page, both can pay! Step 9 says "System confirms the booking" *after* payment, which guarantees double-booked slots and forced refunds.

**Ngozi Okafor (Trust & Safety):**  
> Quote from PRD (Layer 2, Section 2.4): `"7. (Conditional — Under-18 Student only): System routes the booking to the linked Parent/Guardian Approval screen for review and payment authorization."`

And Tunde's race condition is nothing compared to the safeguarding hole in Step 7 and Layer 2 Section 2.1. Look at what happens during onboarding:  
> Quote from PRD (Layer 3, Section 3.3, F-07): `"Any user under 18 cannot activate booking checkout without guardian approval, and guardians can review and pay for bookings from the Guardian Approval screen."`

Nothing stops a 15-year-old student from entering their own secondary email address as the "Parent/Guardian email" and approving their own account! If a minor self-approves a fake guardian email, our entire under-18 safeguarding model collapses.

### Concrete Fixes from Round 1
1. **Slot Reservation Lock (Tunde & Sola):** Add a **10-minute temporary slot lock** `[ASSUMPTION]` when a student/guardian initiates Checkout so two users cannot pay for the same slot simultaneously.
2. **Meeting Link Deadline & Reusable Link Option (Sola & Kemi):** Update Step 10 and `F-09` so tutors must attach a valid `https://` Google Meet or Zoom URL at least **1 hour before session start** `[ASSUMPTION]` (or immediately upon booking for last-minute sessions), with an option to save a default meeting link or paste a unique link per session.
3. **Guardian Identity & Consent Verification (Ngozi):** Update `F-07` and Screen 9 so the Parent/Guardian must complete separate contact verification (distinct email AND Nigerian phone number that cannot match the minor's) plus an explicit parental consent attestation before approving a minor's account or payment.
4. **Pilot Funnel Alignment (Kemi):** Clarify in Layer 1 Section 1.3 that the 30% repeat booking rate is measured across **students who complete at least 1 lesson** (e.g., if 35 unique students complete 50 lessons, ~11+ students rebook), eliminating the mathematical contradiction.

---

## Round 2: Layer 3 (Features, Screens & Edge-Case Blind Spots)

**Ngozi Okafor (Trust & Safety):**  
> Quote from PRD (Layer 3, Section 3.3, F-14): `"Dedicated reporting flow for misconduct or sexualization of students, enabling admins to warn or permanently ban offending tutors."`

"Warn or permanently ban" for *sexualization of a student*? That is dangerously vague. If a tutor sexualizes a minor or solicits a student, issuing a "warning" instead of an immediate suspension and permanent ban is a massive child-safety liability. Furthermore, look at Screen 13:  
> Quote from PRD (Layer 3, Section 3.4): `"13 | Dispute and Reporting Screen | Student, Guardian, Tutor | Submit a lesson dispute with evidence (within 24 hours) or submit a high-priority misconduct/sexualization safety report."`

Mixing routine payment/quality disputes (which have a 3-business-day SLA) on the same screen and workflow as child sexualization reports risks burying urgent safety emergencies under routine refund tickets!

**Tunde Adeyemi (Payments):**  
> Quote from PRD (Layer 3, Section 3.3, F-12): `"Automatic 20% commission deduction per completed lesson, crediting 80% to tutor earnings for weekly Nigerian bank payouts."`  
> Quote from PRD (Layer 3, Section 3.3, F-13): `"Students can raise a dispute within 24 hours; admins manually review evidence and resolve within 3 business days (plus cancellation/no-show handling)."`

Look at what's missing between `F-12` and `F-13`: **Paystack transaction fees and partial-refund commission math!** When a student pays ₦1,000, Paystack charges a processing fee (e.g., ~1.5%). Does imo absorb Paystack's fee out of our 20% (₦200), or is it passed to the student? And if an admin grants a 50% partial refund (₦500 back to student, ₦500 to tutor), does imo take 20% of the retained ₦500 (₦100), or 20% of the original ₦1,000 (₦200)? Leaving this undefined will break the ledger on day one. Also, there is **no screen** where a student or guardian can actually cancel an upcoming booking! Look at the 15 screens in Section 3.4—not one screen mentions a "Cancel Booking" action.

**Sola Bello (Frontend/UX):**  
> Quote from PRD (Layer 3, Section 3.3, F-06): `"Selecting an available slot creates a pending booking record, prevents double-booking of that slot, and routes to payment (or guardian approval for under-18s)."`

Tunde just caught the missing cancellation UI, and here is another missing UI state: look at Screen 11:  
> Quote from PRD (Layer 3, Section 3.4): `"11 | Lesson Completion Screen | Student, Guardian | Click 'Confirm Lesson Delivered', optionally submit a star rating/review, or click 'Report a Problem / Raise Dispute'."`

What happens if a tutor fails to show up and the student wants **Free Rescheduling** instead of a refund? Your Layer 5 edge case says:  
> Quote from PRD (Layer 5, Section 5.3): `"Student may choose either a 100% full refund or free rescheduling to a new slot with the tutor"`

Yet Screen 11 has no "Request Free Reschedule" option, and there is no Reschedule flow anywhere in Layer 3!

**Kemi Lawal (Growth & Ops):**  
> Quote from PRD (Layer 3, Section 3.3, F-03): `"Unverified tutors are hidden from search; once an admin approves their uploaded document, the tutor receives a verified status and appears in search results."`

If we hide unverified tutors completely during onboarding, tutors won't know what their public profile looks like, and we have zero tracking of *why* a tutor was rejected or whether they can re-upload a clearer ID card. A tutor whose Admission Letter is blurry shouldn't hit a dead end; they need a re-submission loop on Screen 15.

### Concrete Fixes from Round 2
1. **Zero-Tolerance Sexualization Rule & Separate Safety Escalation (Ngozi):** Update `F-14` and Screen 13 so any report of sexualization/grooming of a student triggers **immediate automatic account freeze** pending urgent admin review (within 4 hours `[ASSUMPTION]`), with **mandatory permanent ban** upon confirmation (warnings are restricted strictly to non-sexual minor policy infractions like late link posting). Separate "Urgent Safety & Misconduct Report" from "Lesson Payment/Quality Dispute" on Screen 13.
2. **Cancellation Action & Free Reschedule Flow (Tunde & Sola):** Add explicit **Cancel Booking** and **Reschedule Lesson** actions to **Screen 10 (Lesson Details Page)** and **Screen 11 (Lesson Completion / Dispute Screen)** so students, guardians, and tutors can execute early/late cancellations and tutor no-show reschedules cleanly.
3. **Commission & Gateway Fee Accounting Rules (Tunde):** Explicitly record in `F-08` and `F-12` (tagged `[ASSUMPTION]` where awaiting Paystack confirmation) that imo's 20% commission is calculated on the **net retained lesson amount** (so a 50% partial refund of ₦1,000 yields ₦500 refund to student, ₦100 imo commission, and ₦400 tutor payout), and flag Paystack gateway fee bearer responsibility as a mandatory pre-launch confirmation.
4. **Tutor Verification Rejection & Resubmission Loop (Kemi):** Update `F-03` and Screen 4/15 so rejected tutors see the specific rejection reason and can re-upload valid verification documents without creating duplicate accounts.

---

## Round 3: Layer 4 & Layer 5 (Tech Validation, Blockers & Operational Readiness)

**Tunde Adeyemi (Payments):**  
> Quote from PRD (Layer 4, Section 4.3): `"Payment Gateway: Paystack (subject to confirming the appropriate payment-holding and weekly Nigerian bank payout arrangements)"`  
> Quote from PRD (Layer 5, Section 5.1): `"1. Payment Holding & Release Mechanics: How exactly will imo hold payments in escrow and release them to tutors in compliance with Nigerian financial regulations and Paystack's platform rules?"`

This isn't just an "open question"—it is a **hard launch blocker (P0)**. Standard Paystack merchant accounts settle T+1 into your corporate bank account; holding customer funds as an unlicensed escrow agent in Nigeria without using Paystack Split/Subaccount delayed settlement or a licensed escrow partner creates regulatory and chargeback exposure. We must label Open Questions #1 and #2 explicitly as **Launch Blockers** that must be signed off before payment coding starts.

**Ngozi Okafor (Trust & Safety):**  
> Quote from PRD (Layer 4, Section 4.2): `"Restrict access to uploaded verification documents to authorized admins only, and give guardians visibility into linked minor accounts."`

Look at Layer 4 Section 4.2 under Security and Privacy—there is **no data retention or deletion rule** for sensitive Nigerian student IDs, admission letters, and NYSC certificates, nor any rule prohibiting tutors from recording sessions with minors on Google Meet/Zoom without guardian consent! In Nigeria (NDPA — Nigeria Data Protection Act), storing student IDs indefinitely without a retention/deletion policy is a compliance gap.

**Sola Bello (Frontend/UX):**  
> Quote from PRD (Layer 4, Section 4.2): `"Speed: Pages must load quickly even on slower 3G/4G Nigerian mobile connections through lightweight assets, optimized images, minimal client-side bundle bloat, and clear loading states."`

Good principle, but what happens when a student is on the Checkout callback or clicks "Confirm Lesson Delivered" and their MTN/Airtel 3G connection drops mid-request? If the button isn't idempotent (disabled on click with request deduplication), double-tapping on a laggy phone could trigger duplicate disputes or confusing UI errors.

**Kemi Lawal (Growth & Ops):**  
> Quote from PRD (Layer 5, Section 5.4): `"Off-Platform Circumvention (Bypassing 20% Fee) | High | High | Mask personal phone/email contacts before confirmed payment; emphasize escrow protection and frictionless rebooking on imo."`

Masking contacts *before* payment doesn't stop the tutor from handing over their WhatsApp number *during* the Google Meet/Zoom call and telling the student, "Pay me ₦800 directly next time instead of ₦1,000 on imo." We need an explicit **Terms of Service anti-circumvention rule** (account suspension for soliciting off-platform payments) and a **1-click "Book Again" button** on the Student Dashboard and Lesson Completion screen to make staying on imo effortless.

### Concrete Fixes from Round 3
1. **Separate Hard Launch Blockers from Open Questions (Tunde):** Split Layer 5 Section 5.1 into **5.1A Hard Launch Blockers** (Paystack escrow/holding compliance, Nigerian bank payout rails, and NDPA minor consent verification) and **5.1B Open Product Questions** (exact cancellation cutoff hours, document retention periods).
2. **NDPA Data Retention & Anti-Recording Rule (Ngozi):** Add explicit privacy and safeguarding rules to Layer 4 Section 4.2: verification documents are encrypted in private storage, restricted to admins, and deleted/purged upon account deletion or per NDPA retention rules `[ASSUMPTION]`; tutors are strictly prohibited from recording lessons involving under-18 students without explicit written guardian consent.
3. **Idempotent UI Actions & Offline/Timeout Recovery (Sola):** Add a responsiveness/reliability rule in Layer 4 Section 4.2 requiring double-tap protection (idempotent submission states) and clear retry banners on payment callbacks, booking confirmations, and lesson completion buttons.
4. **Post-Lesson Anti-Circumvention & 1-Click Rebooking (Kemi):** Add an anti-circumvention policy in Layer 4/5 prohibiting tutors from soliciting direct off-platform payments, paired with a **"Book Tutor Again"** shortcut on Screen 3 (Student Dashboard) and Screen 11 (Lesson Completion Screen).

---

## Audit Scorecard (v0.1 Evaluation)

| Layer | Rating | Audit Justification |
| :--- | :--- | :--- |
| **Layer 1: What Is This App?** | **Strong** | Contains app name, clear description, version, date, founder/owner, problem statement, concrete numeric v0.1 targets (`100` students, `20` tutors, `50` lessons, `30%` repeat rate), and clear metrics. Minor arithmetic alignment needed on repeat-rate denominator. |
| **Layer 2: Who Is It For?** | **Strong** | Covers target segments, 5 detailed personas with devices, data budgets, and frustrations (all properly tagged `[ASSUMPTION]`), plus cleanly separated User Journey (emotions/frustrations) and User Flow (steps only). Needs slot-lock and guardian verification tightening. |
| **Layer 3: What Are We Building?** | **Weak** | Has MVP scope, 19 prioritized features with completion conditions, AI exclusion rule, and 15 screens—but lacks UI actions for cancelling/rescheduling lessons, lacks meeting-link deadline/validation rules, and merges urgent child-safety reports with routine payment disputes. |
| **Layer 4: How Should It Work?** | **Weak** | Covers all 6 quality pillars, tech stack, responsive platform, and `docs/idea.md` link with zero code/DB design—but misses NDPA data retention for ID documents, anti-recording safeguards for minors, and idempotent button handling on flaky mobile networks. |
| **Layer 5: When and What If?** | **Weak** | Includes blockers/open questions, 8 assumptions, 6 edge cases, risk matrix, and milestones—but fails to separate hard Paystack regulatory/escrow blockers from minor policy questions, and leaves partial-refund commission math and anti-circumvention mechanics underspecified. |

---

## Reliability Check Audit (Rule-by-Rule Evaluation)

| Reliability Check Rule | Verdict | Audit Finding |
| :--- | :--- | :--- |
| **1. Five layers present in exact required order** | **PASS** | Layers 1 through 5 appear in exact sequence with required sub-elements. |
| **2. Zero code or database design included** | **PASS** | Contains zero code snippets, SQL, API schemas, or ERD designs. |
| **3. Original idea and confirmed decisions preserved without silent changes** | **PASS** | Preserves all user decisions (₦1,000+ pricing, 20% commission, Paystack, external Google Meet/Zoom links, under-18 guardian approval/payment, 24-hour auto-release, 3-day admin dispute review, weekly Nigerian bank payouts, no AI in v0.1). |
| **4. All unconfirmed details clearly labelled as `[ASSUMPTION]`** | **PASS** | Unverified estimates and operational defaults are explicitly tagged `[ASSUMPTION]` and consolidated in Layer 5. |
| **5. No external website links included** | **PASS** | Zero external URLs appear in the document; internal reference `docs/idea.md` is properly included. |
| **6. Complete screen inventory mapped to features** | **FAIL (Fixed in v0.2)** | Screen inventory omitted explicit UI flows for booking cancellation, no-show rescheduling, and tutor verification resubmission; remediated in v0.2. |
| **7. Safeguarding & payment edge cases operationally complete** | **FAIL (Fixed in v0.2)** | Guardian email self-approval loophole, sexualization warning vs. mandatory ban ambiguity, and slot-booking race conditions required concrete fixes; remediated in v0.2. |

---

## Ranked List of Top Fixes (Incorporated into v0.2)

1. **[P0 — Critical] Hard Launch Blocker Separation & Paystack Escrow/Fee Rules:** Separate Paystack escrow holding and weekly Nigerian bank payout compliance as hard launch blockers in Layer 5, add a **10-minute slot reservation lock** during checkout to prevent double-booking race conditions, and define 20% commission math on partial refunds (`F-08`, `F-12`, Layer 5).
2. **[P0 — Critical] Child Safeguarding & Anti-Spoofing Hardening:** Require guardian verification via distinct email + Nigerian phone OTP (preventing minors from self-approving with their own email), prohibit unauthorized session recording of under-18s, separate urgent sexualization/safety reports from routine payment disputes, and enforce immediate account freeze + permanent ban upon confirmed sexualization (`F-07`, `F-14`, Screen 13, Layer 4).
3. **[P1 — High] Missing Cancellation, Reschedule & Meeting-Link Deadline Flows:** Add explicit Cancel Booking and Tutor No-Show Free Reschedule actions to Screens 10 and 11, and require tutors to attach a validated Google Meet/Zoom URL at least 1 hour before session start (`F-09`, `F-13`, Screens 10 & 11).
4. **[P1 — High] NDPA Data Privacy & Mobile Network Resilience:** Add verification document encryption, admin-only access, and NDPA retention/deletion rules, plus double-tap idempotency protection for slow 3G/4G Nigerian mobile connections (Layer 4).
5. **[P2 — Medium] Tutor Verification Resubmission & Post-Lesson Rebooking:** Allow rejected tutors to view rejection reasons and re-upload valid academic proof on Screen 15, add a 1-click "Book Again" CTA on Screens 3 and 11 to curb off-platform circumvention, and align the 30% repeat booking metric definition in Layer 1.

---

## Final Verdict

**VERDICT: NOT READY TO BUILD (on v0.1) → READY FOR PRE-BUILD & ENGINEERING KICKOFF (upon adoption of v0.2 and resolution of P0 Paystack Blocker)**

Version `0.1` had a strong strategic foundation but contained critical payment race conditions, guardian verification loopholes, and missing cancellation/rescheduling screen flows that would cause rework during implementation. **Version `0.2` (`docs/imo-prd-v0.2.md`) resolves all product, UX, safety, and specification gaps** and is ready for development preparation once the Paystack escrow holding arrangement (Blocker #1) is confirmed.