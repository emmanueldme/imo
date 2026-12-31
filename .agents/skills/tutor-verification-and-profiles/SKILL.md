# Name & Description
- **Name:** tutor-verification-and-profiles
- **Description:** Implement student and tutor academic profiles, `₦1,000+` pricing and custom session durations, manual admin credential verification, and rejection/resubmission workflows for imo per `docs/imo-prd-v0.3.md`.

## Load When
- Building student or tutor profile forms, Nigerian school/institution/department/level fields, or tutor session length and Naira rate (`>= ₦1,000`) settings.
- Implementing tutor credential uploads (Student ID card, Admission Letter, or NYSC document), admin approval/rejection queues, or tutor document resubmission.
- Restricting access to private verification documents or hiding unverified tutors from search results.

## Skip When
- Working on checkout escrow splits, 24-hour auto-release, weekly bank payouts, or urgent child-safety/sexualization reporting.

## Step-by-Step Instructions
1. Read `agent.md` and `docs/imo-prd-v0.3.md` (Sections 1.1, 2.1–2.2, 3.3 `F-02`, `F-03`, 3.4 Screens 4, 6, 14, 15, 4.2, and 5.1–5.2).
2. Enforce the `₦1,000` minimum lesson price when tutors create or update listings, while allowing tutors to configure their own session durations and rates (`>= ₦1,000`).
3. Keep unverified tutors hidden from student search results until an admin manually approves their uploaded Student ID card, Admission Letter, or NYSC document.
4. When an admin rejects a verification submission, record and display clear rejection feedback so the tutor can re-upload valid proof on Screen 15 without creating duplicate accounts.
5. Restrict verification documents to authorized admins only and apply NDPA-aligned data minimization and retention rules (`[ASSUMPTION]` on retention duration; keep exact verification/retention standards in Open Question #1 marked `[PENDING]`/`[ASSUMPTION]`).

## Done Checklist
- [ ] Tutor listings enforce the `₦1,000` minimum price on creation and edits and display custom session lengths, rates, and academic details accurately.
- [ ] Unverified tutors do not appear in search results; admin approval, clear rejection feedback, and document resubmission work end to end.
- [ ] Verification documents are accessible only to authorized admins with no secrets or exposed sensitive files.
- [ ] Open document-standard and retention questions remain flagged as `[PENDING]` or `[ASSUMPTION]`.

## Example
- **Scenario:** A 400-level tutor uploads an illegible Student ID and sets a `45-minute` session at `₦1,500`; an admin rejects it with a clear reason, the tutor sees the reason and re-uploads a legible ID on Screen 15, and once approved by an admin, the tutor appears in search results while the raw ID remains restricted to admins.