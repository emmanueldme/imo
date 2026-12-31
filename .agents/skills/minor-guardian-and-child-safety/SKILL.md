# Name & Description
- **Name:** minor-guardian-and-child-safety
- **Description:** Enforce under-18 age gating, guardian approval and payment authorization, anti-spoofing and privacy/anti-recording protections for minors, and urgent sexualization/misconduct reporting for imo per `docs/imo-prd-v0.3.md`.

## Load When
- Implementing registration Date of Birth age checks, Guardian Approval screen flows, or minor booking payment routing.
- Building guardian visibility into minor sessions, pre-booking contact masking, NDPA document/data privacy rules, or anti-recording rules for under-18 lessons.
- Implementing urgent child-safety/sexualization reporting, immediate tutor account freeze, or warning/ban admin actions.

## Skip When
- Working on adult-only (18+) search filtering, tutor rate/duration setup, or routine payment/quality disputes unrelated to minor safety or guardian oversight.

## Step-by-Step Instructions
1. Read `agent.md` and `docs/imo-prd-v0.3.md` (Sections 2.1–2.4, 3.3 `F-01`, `F-07`, `F-14`, 3.4 Screens 2, 3, 9, 13, 14, 15, 4.2, and 5.1–5.4). Keep exact guardian OTP/consent mechanics marked `[PENDING]` and urgent triage timing marked `[ASSUMPTION]` unless confirmed.
2. Gate users under 18 so account activation and booking checkout require guardian approval and guardian payment authorization, while adult users (18+) manage their own accounts.
3. Prevent guardian self-approval by requiring guardian contact details distinct from the minor's email/phone and enforcing strict authentication, role, and ownership checks on minor, guardian, and safety records.
4. Keep urgent child-safety/sexualization reports separate from routine disputes; trigger immediate account/listing suspension upon report and enforce mandatory permanent ban on confirmed sexualization (warnings only for minor non-sexual infractions).
5. Preserve pre-booking contact masking, guardian session visibility, NDPA data minimization, and the prohibition against recording under-18 sessions without explicit guardian consent.

## Done Checklist
- [ ] Under-18 users cannot complete checkout without guardian approval and payment authorization; guardian anti-spoofing rules are enforced.
- [ ] Urgent sexualization/misconduct reporting is separated from routine disputes and supports immediate freeze and permanent ban rules.
- [ ] Role/ownership access controls, guardian visibility, pre-booking contact masking, and minor anti-recording/privacy rules match `docs/imo-prd-v0.3.md`.
- [ ] Unconfirmed guardian verification or triage timing items stay marked `[PENDING]` or `[ASSUMPTION]`.

## Example
- **Scenario:** A 16-year-old student enters a Date of Birth under 18 and submits a guardian email matching their own; the system blocks self-approval, requires distinct verified guardian credentials for account/payment approval on Screen 9, and if a guardian files a sexualization report on Screen 13, immediately freezes the tutor's active listings for urgent admin ban review while keeping sensitive records restricted to authorized roles.