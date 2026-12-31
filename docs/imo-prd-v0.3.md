# Product Requirements Document (PRD): imo

- **App Name:** imo
- **Document Version:** 0.3 (Supersedes `docs/imo-prd-v0.2.md` and `docs/imo-prd-v0.1.md`; file removal in repository requires explicit approval per `agent.md`)
- **Date:** December 10, 2026
- **Owner:** IBITAYO EMMANUEL ANUOLUWAPO [Founder & Product Owner]
- **Launch Platform:** Responsive Web Application (Mobile-First, Tablet & Desktop)
- **Target Market:** Nigeria
- **Currency:** Nigerian Naira (`₦`)
- **Project Context Reference:** `docs/idea.md`

---

## Layer 1: What Is This App?

### 1.1 Short Description
**imo** is an online peer-to-peer and institutional tutoring marketplace built as a responsive web application for secondary school, polytechnic, and university students and tutors in Nigeria. It enables students to discover, book, and pay for affordable online lessons—starting from **₦1,000**—with verified peers, departmental seniors, or external tutors using escrow-style payment protection and a 20% platform commission model.

### 1.2 Problem Statement
Students across Nigerian secondary schools, polytechnics, and universities frequently miss classes or attend lectures without fully grasping the concepts being taught. Large class sizes, fast-paced syllabus coverage, lecturer teaching styles, and unavoidable absences leave learners behind. Existing tutoring options are often expensive, physically constrained, fragmented, or disconnected from a student’s specific school curriculum and course codes. Students need an affordable, trusted, online way to connect with qualified peers or tutors from their own class, department, institution, or across Nigeria to explain specific subjects and courses.

### 1.3 Product Goals & Success Metrics (v0.3 Pilot Targets)

| Goal Category | Specific v0.3 Target | Success Metric / Measurement |
| :--- | :--- | :--- |
| **Student Acquisition** | **100** registered students | Total verified student accounts created (adult self-serve + guardian-verified minor accounts). |
| **Tutor Supply** | **20** verified tutors | Total tutor accounts approved through manual admin credential review. |
| **Transaction & Delivery Volume** | **50** successfully completed lessons | Total paid sessions marked as completed (via student confirmation or 24-hour dispute-free auto-release). |
| **Student Retention & Repeat Usage** | **At least 30%** repeat booking rate | Percentage of **students who complete at least one lesson** who subsequently book and complete a second lesson (e.g., if 35 unique students complete 50 lessons, at least 11 students complete 2+ lessons). |
| **Marketplace Reliability** | **> 90%** dispute-free completion rate `[ASSUMPTION]` | Percentage of paid lessons completed without a student dispute or tutor no-show. |
| **Monetization Integrity** | **20%** commission captured per completed lesson | Accurate deduction of 20% imo platformz

## Layer 2: Who Is It For?

### 2.1 Target Users
1. **Secondary School Students (Under 18) & Parents/Guardians:** Junior and senior secondary school students across Nigeria needing subject explanations (e.g., Mathematics, English, Sciences, WAEC/NECO/JAMB prep). Students under 18 require verified parent/guardian involvement for account approval and payment authorization.
2. **Tertiary Institution Students (18+):** Undergraduate university students, polytechnic students (ND/HND), and college of education students seeking explanations for specific courses or missed lectures from coursemates, departmental seniors, or external tutors.
3. **Peer, Departmental & External Tutors:** High-performing students, graduates, NYSC members, and subject-matter tutors from the same class, department, institution, or other Nigerian institutions who set their own session lengths and rates (starting from **₦1,000**).

---

### 2.2 User Personas

#### Persona 1: Tunde — Tertiary Student (18+)
- **Role:** 200-Level Mechanical Engineering Student at a Nigerian Federal University.
- **Device:** Mid-range Android smartphone (e.g., Tecno/Infinix, 4GB RAM) `[ASSUMPTION]`.
- **Estimated Data Budget:** ₦3,000–₦5,000/month (~10GB–15GB mobile data bundle) `[ASSUMPTION]`.
- **Core Needs:** Quick, affordable 30–60 minute explanations of specific departmental course codes (e.g., MTH 201, MEC 203) from a coursemate or senior who knows the exact curriculum.
- **Frustrations:**
  - Misses morning lectures due to transportation or overcrowded halls and struggles to catch up from photocopied notes alone.
  - Cannot afford expensive private home tutors; needs micro-sessions starting around ₦1,000–₦2,000.
  - Worries about paying a stranger via bank transfer only for the person to disappear without teaching.

#### Persona 2: Chidinma — Secondary School Student (Under 18)
- **Role:** SS2 Science Student (16 years old) in Lagos preparing for school exams and WAEC.
- **Device:** Shared family Android phone or entry-level tablet/laptop at home `[ASSUMPTION]`.
- **Estimated Data Budget:** Relies on home Wi-Fi or parent-funded mobile hotspot (~5GB–10GB/month) `[ASSUMPTION]`.
- **Core Needs:** Step-by-step explanations in Physics and Further Mathematics after school hours from an approachable, verified tutor.
- **Frustrations:**
  - Feels intimidated asking repeated questions in a noisy classroom.
  - Does not own a personal debit card or bank account to pay for lessons independently.
  - Needs a safe online environment with clear parental oversight.

#### Persona 3: Mrs. Adeyemi — Parent / Guardian
- **Role:** Working mother of two secondary school students (SS1 and SS3) in Abuja.
- **Device:** iPhone / modern Android smartphone and work laptop `[ASSUMPTION]`.
- **Estimated Data Budget:** ₦10,000+/month broadband/mobile data plan `[ASSUMPTION]`.
- **Core Needs:** Vetted, affordable academic support for her children without having unverified strangers visit her home, alongside full visibility into spending and child safety.
- **Frustrations:**
  - Traditional home lesson teachers charge high monthly fees even when her children only need help with specific topics.
  - Deeply concerned about online child safety, unauthorized call recording, or inappropriate contact with adults.
  - Wants payment protection so money is only released when a lesson actually holds.

#### Persona 4: Emeka — Peer & Departmental Tutor
- **Role:** 400-Level Computer Science Student / NYSC Corp Member.
- **Device:** Windows laptop (used for hosting Google Meet/Zoom) and Android smartphone `[ASSUMPTION]`.
- **Estimated Data Budget:** ₦6,000–₦10,000/month (~20GB–30GB data for video calls and coursework) `[ASSUMPTION]`.
- **Core Needs:** Flexible income by teaching 100-level and 200-level courses (e.g., CSC 101, GST/GNS courses) online on his own schedule, setting his own rates and session durations.
- **Frustrations:**
  - Students ask for free explanations constantly or delay paying after he spends time and mobile data explaining a topic.
  - Wants guaranteed payout once he delivers a lesson, transferred reliably to his Nigerian bank account every week.

#### Persona 5: Amina — External / Cross-Institution Subject Tutor
- **Role:** University graduate and experienced Mathematics & Chemistry tutor teaching secondary and tertiary students nationwide.
- **Device:** Laptop and smartphone with backup mobile router (MiFi) `[ASSUMPTION]`.
- **Estimated Data Budget:** ₦12,000/month (~40GB data budget for frequent online sessions) `[ASSUMPTION]`.
- **Core Needs:** A structured marketplace to reach students beyond her immediate neighborhood, showcase her verified credentials, manage her calendar, and receive predictable weekly earnings.
- **Frustrations:**
  - Relies on word-of-mouth WhatsApp referrals with inconsistent scheduling and frequent last-minute student cancellations without compensation.

---

### 2.3 Primary User Journey (Emotions, Expectations & Frustrations)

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

---

## Layer 3: What Are We Building?

### 3.1 MVP Scope Definition

#### Included in MVP (v0.3)
- Responsive web application supporting mobile phones, tablets, and desktops.
- Secondary school students (under 18 with verified parent/guardian approval & payment) and tertiary institution students (18+).
- Tutor onboarding with manual admin credential verification (Student ID card, Admission Letter, or NYSC document), including rejection reason feedback and document resubmission.
- Tutor-configured session lengths, custom pricing (starting at **₦1,000**), and tutor-supplied external meeting links (Google Meet or Zoom) with pre-session deadline enforcement `[ASSUMPTION]`.
- Search and filtering by subject/course code, class, department, institution, price, and availability.
- Booking & scheduling with temporary checkout slot locking (`[ASSUMPTION]`) (Instant Booking as core; Request-to-Book as `Should Have` if it does not delay core booking), plus explicit booking cancellation and tutor no-show rescheduling flows.
- In-app Naira payments with payment holding (escrow), 20% platform commission (including clear partial-refund commission rules `[ASSUMPTION]`), student completion confirmation, 24-hour automatic payment release, and weekly Nigerian bank transfer payouts.
- Dispute reporting with 3-business-day manual admin review, and a dedicated urgent child-safety/sexualization reporting flow enforcing immediate account freeze and permanent ban upon confirmation.

#### Excluded from MVP (Deferred to Later)
- Primary school learners.
- Native embedded in-app video calling or whiteboard classrooms.
- AI-powered tutor matching or automated recommendations.
- Group lessons / multi-student classes.
- Native iOS and Android mobile apps.
- Advanced learning analytics and study tools.

---

### 3.2 AI Behaviour Rules
**Not Applicable for v0.3:** **imo** will **not** use AI as a core feature in version 0.3. All tutor search, filtering, verification, and dispute reviews rely on deterministic rules and human administration so the MVP stays focused on connecting students with tutors and making lessons and payments reliable.

---

### 3.3 Feature Specifications (Priorities & Completion Conditions)

| ID | Feature Name | Simple Description | Priority | Condition Considered Complete ("Done") |
| :--- | :--- | :--- | :--- | :--- |
| **F-01** | **Student & Tutor Registration and Sign-In** | Account creation, login, role selection (Student, Parent/Guardian, Tutor), and Date of Birth age check. | **Must Have** | Users can register, sign in, reset passwords, and be routed to the correct role onboarding flow with under-18 users flagged for verified guardian linking. |
| **F-02** | **Student & Tutor Profiles** | Academic profiles capturing school/institution, faculty, department, class/level, subjects/courses, and tutor bio/pricing/session lengths (min ₦1,000). | **Must Have** | Students can save their academic details, and tutors can publish subjects, custom session durations, and rates ($\ge$ ₦1,000) visible on their profile. |
| **F-03** | **Tutor Verification via Manual Admin Review** | Tutors upload academic proof (Student ID, Admission Letter, or NYSC document); admins review, approve, or reject with reason for resubmission. | **Must Have** | Unverified tutors are hidden from search; admins can approve (granting verified badge and search visibility) or reject with clear feedback allowing tutors to re-upload documents. |
| **F-04** | **Tutor Search & Filtering** | Search bar and filters by subject/course code, class, department, institution, price, and availability. | **Must Have** | Students can search by keyword and combine filters to view matching verified tutors accurately on mobile and desktop. |
| **F-05** | **Tutor Profile Viewing** | Public profile page displaying tutor credentials, institution/department, courses, custom session lengths, Naira rates, and availability. | **Must Have** | Clicking any tutor card opens their full profile with accurate pricing, session length, bio, and available slots. |
| **F-06** | **Booking, Scheduling & Cancellation/Rescheduling** | Students select an open slot (locked temporarily during checkout `[ASSUMPTION]`), or cancel/reschedule according to policy; includes 1-click "Book Again" post-lesson. | **Must Have** | Selecting a slot locks it during checkout, prevents double-booking, supports early/late cancellation and no-show rescheduling, and lets completed students rebook in one click. |
| **F-07** | **Guardian Involvement & Anti-Spoofing for Under-18 Users** | Mandatory linking of a verified parent/guardian (distinct email & Nigerian phone OTP) to approve minor accounts, authorize payments, and view lesson/safety info. | **Must Have** | Under-18 accounts cannot approve themselves using the minor's email/phone; guardian approval and payment checkout require verified separate guardian credentials. |
| **F-08** | **In-App Payments & Escrow Holding** | Naira payment checkout with funds held securely by imo until lesson completion criteria are met, with webhook/transaction recovery if confirmation lags. | **Must Have** | Successful payment moves the booking to `Confirmed`, records funds as `Held` in escrow, and recovers orphaned paid callbacks automatically. |
| **F-09** | **Tutor-Provided Meeting Links (Google Meet / Zoom)** | Tutors input a validated Google Meet or Zoom URL (default or per-booking) before the pre-session deadline `[ASSUMPTION]`, revealed only to paid learners/guardians. | **Must Have** | Tutors can save a validated `https://` Meet/Zoom URL before the deadline, automated reminders fire if missing, and paid students/guardians can launch it on Lesson Details. |
| **F-10** | **Lesson Completion Confirmation** | Post-lesson screen where the student (or guardian) confirms the lesson was delivered. | **Must Have** | Clicking "Confirm Lesson Delivered" (idempotent single submission) updates booking status to `Completed` and triggers escrow release calculation. |
| **F-11** | **24-Hour Automatic Payment Release** | Automated release of held escrow funds 24 hours after scheduled lesson end time if the student has not responded and no dispute/safety report is open. | **Must Have** | Exactly 24 hours post-lesson end time, any unconfirmed booking with zero active disputes automatically transitions to `Completed` and releases funds to tutor earnings. |
| **F-12** | **20% Platform Commission & Tutor Payout Tracking** | Automatic 20% commission deduction on completed or retained partial-refund balances (`[ASSUMPTION]`), crediting 80% to tutor earnings for weekly Nigerian bank payouts. | **Must Have** | Every completed or partially retained lesson logs 20% platform commission and 80% tutor net earnings, and tutors can track balances, bank details, and weekly payout statuses. |
| **F-13** | **Basic Dispute Reporting & Admin Review** | Students can raise a payment/quality dispute within 24 hours; admins manually review evidence and resolve within 3 business days. | **Must Have** | Raising a dispute freezes the 24-hour auto-release, displays the case in the Admin Dashboard with SLA timer, and allows an admin to issue a full refund, partial refund, or tutor release. |
| **F-14** | **Child Safeguarding & Misconduct Reporting** | Separate urgent reporting flow for sexualization or misconduct; immediately freezes tutor account pending urgent admin review (`[ASSUMPTION]`) with mandatory permanent ban for confirmed sexualization. | **Must Have** | Submitting a sexualization/safety report immediately suspends the tutor's active listings, alerts admins as urgent priority, and supports permanent account ban (warnings allowed only for minor non-sexual infractions). |
| **F-15** | **Ratings & Reviews** | Students can leave a 1–5 star rating and text review after confirming lesson completion. | **Should Have** | Completed lessons allow one rating/review per booking, and average ratings display accurately on the Tutor Profile. |
| **F-16** | **Notifications (Bookings, Payments & Lesson Updates)** | Email and in-app notifications for booking, guardian approval, payment, missing meeting link alerts, completion, and payout events. | **Should Have** | Users receive timely in-app and email alerts for each triggered lifecycle event without duplicate sends. |
| **F-17** | **Request-to-Book Functionality** | Option for students to request a custom time slot that the tutor must accept before payment (implemented only if it does not delay core booking). | **Should Have** | Students can submit a booking request, tutors can accept/decline, and acceptance unlocks payment checkout without impacting Instant Booking stability. |
| **F-18** | **AI Tutor Matching & Advanced Recommendations** | Automated ranking and AI-driven tutor suggestions based on learning behavior. | **Later** | Deferred to post-MVP release. |
| **F-19** | **In-App Video Calling & Advanced Analytics** | Embedded video/whiteboard classroom and deep student/tutor performance analytics. | **Later** | Deferred to post-MVP release. |

---

### 3.4 Complete Screen Inventory & Feature Mapping

| # | Screen Name | Primary User(s) | What Users Can Do on This Screen | Mapped Features |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Landing Page** | All Visitors | Understand imo's value proposition, browse featured subjects/pricing (from ₦1,000), search tutors, and click Sign Up or Log In. | F-01, F-04 |
| **2** | **Sign-Up and Login** | Student, Guardian, Tutor, Admin | Create an account (with Date of Birth age check and distinct guardian contact requirement for under-18s), select role, sign in, or reset password. | F-01, F-07 |
| **3** | **Student Dashboard** | Adult Student, Minor Student | View upcoming/past lessons, active booking statuses, guardian approval status (if under 18), 1-click "Book Again" shortcuts, quick search, and notifications. | F-01, F-02, F-06, F-07, F-16 |
| **4** | **Tutor Dashboard** | Tutor | View verification status (and rejection feedback if applicable), manage availability/rates/subjects/default meeting link, view upcoming bookings, and see summary earnings. | F-02, F-03, F-06, F-09, F-12, F-16 |
| **5** | **Search Results** | Student, Guardian | Enter subject/course code keywords, apply filters (class, department, institution, price, availability), and select a tutor. | F-04 |
| **6** | **Tutor Profile** | Student, Guardian | View tutor bio, verified badge, institution/department, subjects/course codes, session durations, rates, reviews, and open slots. | F-05, F-15 |
| **7** | **Booking Page** | Student, Guardian | Choose subject/course, select session length and available time slot (activating temporary checkout lock), enter topic notes, and initiate checkout or guardian approval. | F-06, F-07, F-17 |
| **8** | **Checkout Page** | Adult Student, Guardian | Review lesson price, slot reservation timer, and cancellation policy summary; pay securely with double-tap protection and view escrow confirmation. | F-08 |
| **9** | **Guardian Approval Screen** | Parent / Guardian | Complete guardian contact verification, review linked minor's account request or pending lesson booking, approve/decline, proceed to checkout, and monitor child's sessions. | F-07, F-08 |
| **10** | **Lesson Details Page** | Student, Guardian, Tutor | View scheduled date/time, topic notes, escrow status, meeting link status/launch button (tutor attaches validated Google Meet/Zoom link), or click **Cancel Booking** / **Reschedule**. | F-06, F-09, F-16 |
| **11** | **Lesson Completion Screen** | Student, Guardian | Click **Confirm Lesson Delivered**, optionally submit a star rating/review, click **Book Tutor Again**, claim **Tutor No-Show (Refund or Free Reschedule)**, or raise a dispute. | F-06, F-10, F-11, F-13, F-15 |
| **12** | **Earnings and Payout Screen** | Tutor | View held escrow vs. available balance, per-lesson 20% commission breakdown (including partial-refund splits), Nigerian bank account details, and weekly payout history. | F-12 |
| **13** | **Dispute and Safety Reporting Screen** | Student, Guardian, Tutor | Choose between (A) **Lesson Payment/Quality Dispute** (submit evidence within 24 hours) or (B) **Urgent Child Safety / Sexualization Report** (triggers immediate tutor account freeze). | F-13, F-14 |
| **14** | **Admin Dashboard** | Admin | Review/approve/reject tutor credentials, mediate open disputes within 3 business days, action urgent safety/sexualization reports (permanent bans vs. minor policy warnings), and audit escrow/commission logs. | F-03, F-12, F-13, F-14 |
| **15** | **Profile & Verification Settings** | Student, Guardian, Tutor | Edit academic profile details; tutors upload or re-upload Student ID/Admission Letter/NYSC documents and configure NUBAN bank details; guardians manage linked minor accounts. | F-02, F-03, F-07, F-12 |

---

## Layer 4: How Should It Work?

### 4.1 Platform & Project References
- **Launch Platform:** Responsive Web Application designed mobile-first to work seamlessly across mobile phones, tablets, and desktop computers.
- **Related Project Context Files:** `docs/idea.md` (and `agent.md` for coding-agent engineering instructions and approved technical stack).

---

### 4.2 Quality Requirements

| Quality Dimension | Requirement & Target Behavior |
| :--- | :--- |
| **Speed & Network Resilience** | Pages must load quickly even on slower 3G/4G Nigerian mobile connections through lightweight assets, optimized images, minimal client-side bundle bloat, and clear loading states (target initial load under 3 seconds `[ASSUMPTION]`). Critical user actions (Checkout, Confirm Lesson Delivered, Dispute Submit) must prevent duplicate submissions on flaky mobile connections. |
| **Security & Data Integrity** | Protect user accounts, authentication sessions, payment confirmations/webhooks, and sensitive verification documents (Student IDs, Admission Letters, NYSC certificates) with strict role/ownership access controls, encrypted transport, and server-side payment verification. Personal contact details remain masked pre-booking, and off-platform payment solicitation is prohibited. |
| **Privacy & Child Protection** | Collect only data strictly required to operate the service (academic affiliation, age/guardian consent, verification proof, and payout bank details) in alignment with Nigerian data protection principles (NDPA). Uploaded verification documents are restricted to authorized admins and purged upon account deletion or retention expiry `[ASSUMPTION]`. Tutors are strictly prohibited from recording sessions with under-18 students without explicit guardian consent. |
| **Cost** | Keep MVP infrastructure and operational overhead lean and predictable by avoiding custom video-streaming infrastructure (relying on tutor-supplied Google Meet/Zoom links) and using cost-conscious managed services aligned with the active stack in `agent.md`. |
| **Accessibility** | Use legible typography, sufficient color contrast, clear form labels/error messages, keyboard-navigable controls, and large touch-friendly buttons suitable for mobile screens. |
| **Responsiveness** | Design mobile-first (360px+ viewport widths) so students can search, book, and confirm lessons effortlessly on smartphones, while scaling cleanly to tablets and desktop screens for tutors and admins. |

---

### 4.3 Proposed Integrations & Pending Technical Decisions
- **Payment & Notification Integrations:** Payment gateway (Paystack proposed in earlier drafts, subject to confirming escrow holding, fee responsibility, and weekly Nigerian bank payout arrangements) and email/in-app notifications initially.
- **Lesson Conferencing:** External tutor-supplied links (Google Meet or Zoom).
- **Backend / Database / ORM Alignment:** Technical stack details, confirmed versions, and repository/database tooling are maintained authoritatively in `agent.md` (`[PENDING]` where backend/ORM/database stack reconciliation between earlier drafts is still awaiting confirmation).

---

## Layer 5: When and What If?

### 5.1A Hard Launch Blockers (Must Resolve Before Payment/Auth Build)
1. **Escrow Holding, Payment Gateway & Weekly Payout Mechanics:** Confirm the exact payment provider arrangement (including Paystack holding/settlement rules and transaction fee responsibility) that allows **imo** to legally hold student payments and disburse 80% weekly to Nigerian bank accounts.
2. **Backend, Database & ORM Stack Confirmation:** Reconcile and confirm the backend/data layer (`[PENDING]` reconciliation across project notes: Supabase vs. PostgreSQL with Prisma ORM) so application data and auth work are built on a single confirmed stack.
3. **Guardian Identity & Consent Verification Mechanism:** Confirm the exact verification workflow (distinct guardian email + Nigerian phone OTP verification and parental consent attestation) to prevent under-18 students from bypassing guardian approval with a secondary personal email.

### 5.1B Open Product Questions Requiring Investigation
1. **Tutor Verification Document Standards & Retention:** What exact visual/validity checks apply to Student ID cards, Admission Letters, and NYSC documents, and what exact retention period applies after verification or account closure?
2. **Exact Cancellation Cutoff Hours & Refund Splits:** What exact hour threshold separates "early cancellation" (100% refund) from "late cancellation" (partial refund percentage), and what exact forfeiture rules apply when a student fails to attend?
3. **Standardized Post-Payment Dispute Rubric:** What specific evidence thresholds govern full refunds vs. partial refunds vs. tutor payouts when a student disputes lesson quality or delivery?

---

### 5.2 Consolidated Assumptions Register
All details below are explicit **`[ASSUMPTION]`** items where confirmed decisions or user research are not yet established:

1. **`[ASSUMPTION - Persona Devices & Data Budgets]`:** Specific smartphone/laptop models and monthly Naira/GB data budgets listed in Layer 2 personas are representative estimates for Nigerian students, parents, and tutors rather than findings from primary field surveys.
2. **`[ASSUMPTION - Marketplace Reliability Target]`:** A target of >90% dispute-free lesson completion is assumed as a healthy operational baseline for the v0.3 pilot.
3. **`[ASSUMPTION - Page Load Performance Target]`:** A target page load time of under 3 seconds on mobile networks is assumed as a practical benchmark for speed optimization.
4. **`[ASSUMPTION - Checkout Slot Reservation Lock]`:** A 10-minute temporary slot reservation lock during Checkout is assumed to prevent two students from paying for the same tutor time slot simultaneously.
5. **`[ASSUMPTION - Meeting Link Pre-Session Deadline]`:** Tutors are assumed to be required to attach a valid `https://` Google Meet or Zoom link at least 1 hour prior to scheduled start time (or immediately upon booking for sessions booked less than 1 hour in advance).
6. **`[ASSUMPTION - Cancellation Cutoff & Partial-Refund Commission Split]`:** Early cancellation is assumed to be more than 6 hours before lesson start (100% refund); late cancellation within 6 hours is assumed to yield a 50% refund to payer and 50% retained balance (from which imo deducts 20% commission and credits 80% of the retained portion to the tutor), pending confirmation in Open Question #2.
7. **`[ASSUMPTION - No-Show Grace Period]`:** A 15-minute waiting grace period from scheduled start time is assumed before either party can declare a no-show.
8. **`[ASSUMPTION - Request-to-Book Expiry]`:** If Request-to-Book (`Should Have`) is included, unanswered requests are assumed to expire after 12 hours (or 2 hours before start time) so slots do not remain blocked indefinitely.
9. **`[ASSUMPTION - Dispute Counter-Evidence & Urgent Safety SLA]`:** Tutors are assumed to have 24 hours after a routine dispute is filed to submit counter-evidence (within the 3-business-day admin resolution SLA), while urgent child-safety/sexualization reports trigger an immediate account freeze with a 4-hour urgent admin triage target.
10. **`[ASSUMPTION - Weekly Payout Settlement Day & Minimum]`:** Weekly Nigerian bank transfer payouts are assumed to run every Friday for tutors with a minimum available balance of ₦1,000 (balances below ₦1,000 roll over to the next week).

---

### 5.3 Realistic Edge Cases

| # | Edge Case Scenario | Expected System & Operational Handling |
| :--- | :--- | :--- |
| **1** | **Student pays for a lesson, but the tutor never attends.** | Student reports tutor absence on Screen 11 within 24 hours. Escrow release is frozen immediately. Student chooses either a **100% full refund** OR **free rescheduling** to a new slot with the tutor, and the tutor receives a reliability strike. |
| **2** | **Tutor provides a meeting link, but the link does not work (or is missing past the deadline).** | Automated reminder alerts the tutor 1 hour before start `[ASSUMPTION]`. If the link is missing or broken at start time, the student messages the tutor in-app, captures screenshot/timestamp evidence, and raises a dispute within 24 hours for a full refund or free reschedule. |
| **3** | **Student attends the lesson but refuses to confirm completion (and does not raise a dispute).** | Because the student takes no action and raises no dispute, the **24-hour automatic payment release** triggers 24 hours after the scheduled lesson end time, marking the lesson as `Completed`, deducting imo's 20% commission, and crediting 80% to the tutor's earnings. |
| **4** | **Student reports that the tutor did not deliver the promised lesson (e.g., ended early, unprepared, or wrong topic).** | Student submits a dispute on Screen 13 within 24 hours with evidence. Auto-release is paused (`Disputed`). Admin manually reviews both parties' submissions within **3 business days** and issues a full refund, partial refund (with 20% commission applied only to retained funds `[ASSUMPTION]`), or tutor payout. |
| **5** | **Payment succeeds, but the booking confirmation fails in imo (e.g., network timeout or slot race condition).** | Temporary slot locking `[ASSUMPTION]` prevents concurrent bookings, and server-side payment/webhook verification automatically recovers and confirms the paid booking if the browser drops during redirect; if an unexpected conflict occurs, the payment is flagged for immediate full refund. |
| **6** | **Tutor exhibits inappropriate behavior or sexualizes a student during messaging or a lesson.** | Student or guardian submits an **Urgent Child Safety / Sexualization Report** on Screen 13. The tutor's account and active listings are **immediately frozen**, admins receive an urgent alert, affected sessions are refunded, and confirmed sexualization results in a **mandatory permanent ban**. |
| **7** | **Under-18 student enters their own secondary email address as the Parent/Guardian contact.** | System blocks signup/approval if the guardian email or Nigerian phone number matches the student's credentials and requires separate guardian OTP verification and parental consent confirmation on Screen 9. |

---

### 5.4 Risk Matrix

| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| **Payment Escrow / Holding Compliance Delay** | Medium | High | Treat payment holding/settlement validation as a P0 hard blocker during Milestone 1 before building checkout functionality. |
| **Child Safety / Tutor Misconduct** | Medium | Critical | Enforce verified guardian OTP approval and visibility for under-18s; prohibit unauthorized recording of minors; enforce immediate account freeze and permanent ban for sexualization. |
| **Off-Platform Circumvention (Bypassing 20% Fee)** | High | High | Mask contacts pre-booking; prohibit off-platform payment solicitation in Terms of Service; provide 1-click "Book Tutor Again" shortcuts and escrow protection. |
| **Fake Tutor Verification Documents** | Medium | High | Require manual admin inspection of Student ID, Admission Letter, or NYSC documents before listing activation, with rejection/resubmission audit trails. |
| **Low Initial Liquidity (Empty Searches)** | Medium | High | Focus initial pilot onboarding on high-demand subjects/courses across a targeted set of Nigerian secondary schools and tertiary institutions. |

---

### 5.5 Optional Milestones

| Phase | Milestone Name | Key Deliverables |
| :--- | :--- | :--- |
| **Milestone 1** | **Development Preparation & Blocker Resolution** | Resolve P0 payment escrow/payout setup, backend/database stack reconciliation, and guardian OTP verification flow; finalize cancellation cutoffs and dispute rubric; set up repository and environment per `agent.md`; finalize wireframes for all 15 screens. |
| **Milestone 2** | **MVP Implementation** | Build authentication & verified under-18 guardian approval, tutor onboarding/verification/resubmission, search & filters, slot-locked booking & cancellation/rescheduling, escrow checkout, validated meeting link sharing, 24-hour auto-release, 20% commission ledger, weekly payout tracking, and separate dispute/safety workflows. |
| **Milestone 3** | **Internal Testing & QA** | End-to-end testing of all payment, webhook recovery, escrow hold, 24-hour auto-release, dispute freeze, guardian anti-spoofing, mobile 3G responsiveness, and all 7 edge cases in a non-production test environment. |
| **Milestone 4** | **Pilot Launch (v0.3 Goals)** | Onboard initial **20 verified tutors** and **100 registered students** across target Nigerian secondary and tertiary institutions; achieve **50 completed lessons** and **$\ge$ 30% repeat bookings** among completed learners. |
| **Milestone 5** | **Post-Launch Improvements** | Iterate on pilot feedback, refine cancellation/dispute policies, and evaluate `Should Have` / `Later` items (such as Request-to-Book enhancements, primary school expansion, or advanced matching). |

---

## Final Reliability Check (Layer-by-Layer Audit — v0.3)

| Layer | Harmonisation & PRD Requirements Checked | Status | Notes |
| :--- | :--- | :--- | :--- |
| **Layer 1: What Is This App?** | App name (`imo`), short description, version `0.3`, date (`December 10, 2026`), owner (`IBITAYO EMMANUEL ANUOLUWAPO [Founder & Product Owner]`), problem solved, aligned numeric goals (`100` students, `20` verified tutors, `50` completed lessons, `30%` repeat bookings among completed learners), and success metrics. | **PASS** | Owns product vision and objectives without prescribing coding-agent workflow rules. |
| **Layer 2: Who Is It For?** | Target users, five personas each with device, data budget, and frustrations (`[ASSUMPTION]` labelled), clearly labelled **User Journey** (with emotions, expectations, and frustrations), and separate clearly labelled **User Flow** (steps only). | **PASS** | Preserves all five personas, journey stages, and flow steps with `[ASSUMPTION]` tags intact. |
| **Layer 3: What Are We Building?** | Included vs. excluded MVP scope, all 19 features with simple descriptions, priorities (`Must Have`, `Should Have`, `Later`), and "Done" conditions; all 15 screens mapped to features; explicit non-AI rule. | **PASS** | Retains all MVP priorities, completion conditions, screen mappings, and non-AI scope. |
| **Layer 4: How Should It Work?** | Quality requirements for speed/idempotency, security, privacy/NDPA retention & anti-recording safeguards, cost, accessibility, and responsiveness; reference to `docs/idea.md` and `agent.md`; zero code or database design. | **PASS** | Defers coding-agent implementation details and stack reconciliation cleanly to `agent.md` without code or schema design. |
| **Layer 5: When and What If?** | Separated P0 hard launch blockers vs. open questions, 10 clearly labelled assumptions (`[ASSUMPTION]`), 7 realistic edge cases, risk matrix, 5 optional milestones, zero external website links, and this layer-by-layer reliability check. | **PASS** | Preserves all blockers, open questions, assumptions, edge cases, risks, and milestones; file deletion approval is governed by `agent.md`. |