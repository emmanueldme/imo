# Name & Description
- **Name:** booking-scheduling-and-lessons
- **Description:** Implement tutor discovery and filtering, slot selection with temporary checkout locking, race-condition protection, early/late cancellations, tutor no-show rescheduling, and validated Google Meet or Zoom link workflows for imo per `docs/imo-prd-v0.3.md`.

## Load When
- Building search and filtering by subject/course code, class, department, institution, price, or availability.
- Implementing booking slot selection, temporary checkout slot locks (`[ASSUMPTION]`), concurrent booking race-condition handling, optional Request-to-Book (`Should Have`), cancellation/rescheduling, or 1-click "Book Again".
- Implementing tutor-supplied Google Meet or Zoom links, pre-session link deadlines (`[ASSUMPTION]`), or no-show refund/reschedule choices.

## Skip When
- Working on escrow commission ledgers, weekly Nigerian bank payouts, guardian anti-spoofing, or urgent child-safety/sexualization reporting.

## Step-by-Step Instructions
1. Read `agent.md` and `docs/imo-prd-v0.3.md` (Sections 2.2–2.4, 3.1, 3.3 `F-04`–`F-06`, `F-09`, `F-17`, 3.4 Screens 1, 3–7, 10–11, and 5.1–5.3).
2. **Simultaneous booking race condition:** What can go wrong: two students select the same tutor time slot at nearly the same moment and both attempt to pay, risking a double booking or a student paying for an already-taken slot. Prevent by acquiring a temporary slot reservation lock (`[ASSUMPTION]` 10-minute lock during checkout) and enforcing atomic availability checks before finalizing payment confirmation. Detect and recover from lock conflicts/expiry by releasing stale locks cleanly, blocking conflicting slot confirmation, and routing any unexpected post-payment slot conflict to immediate refund or priority rebooking so students are never double-booked or left with unfulfilled charges.
3. Support search and filtering across subjects/course codes, educational levels/classes, departments, institutions, prices (`₦1,000+`), and availability, keeping Instant Booking as core and Request-to-Book `Should Have` without delaying core booking.
4. Provide explicit booking cancellation (`[ASSUMPTION]` cutoff/split pending confirmation) and tutor no-show rescheduling controls on Lesson Details / Lesson Completion screens, allowing a student to choose a full refund or free reschedule when a tutor fails to attend.
5. Require tutors to supply a valid `https://` Google Meet or Zoom link before the pre-session deadline (`[ASSUMPTION]`), reveal it only to paid learners/guardians, and surface 1-click "Book Tutor Again" after completion.

## Done Checklist
- [ ] Concurrent slot selection and checkout race conditions prevent double bookings and protect students from paying for conflicting slots.
- [ ] Search and filters return verified tutors accurately across mobile-first and desktop viewports.
- [ ] Temporary checkout lock (`[ASSUMPTION]`), cancellation, tutor no-show refund/reschedule, and 1-click rebooking align with `docs/imo-prd-v0.3.md`.
- [ ] Validated Google Meet/Zoom link entry, deadline reminders (`[ASSUMPTION]`), paid-only link access, and `[PENDING]` items are respected.

## Example
- **Scenario:** Student A and Student B open the same `4:00 PM` slot for `CSC 101` simultaneously; Student A's checkout acquires the temporary slot lock (`[ASSUMPTION]`), Student B is prevented from double-booking the locked slot before paying, and if a rare race/payment conflict ever occurs after payment, the system flags it for immediate refund rather than double-booking the tutor.