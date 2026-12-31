# Name & Description
- **Name:** escrow-payments-and-disputes
- **Description:** Implement escrow payment holding, the 20% platform commission and 80% tutor share, 24-hour automatic release, weekly Nigerian bank payout tracking, routine payment/quality dispute handling, and payment/webhook failure resilience for imo per `docs/imo-prd-v0.3.md`.

## Load When
- Implementing checkout, escrow ledger states, 20% commission / 80% tutor earnings calculations, or partial-refund commission splits (`[ASSUMPTION]`).
- Building 24-hour post-session automatic payment release, weekly Nigerian bank payout tracking, or 3-business-day routine payment/quality dispute workflows.
- Handling network drops during payment, missing Paystack webhooks, duplicate webhook notifications, or payment callback recovery.

## Skip When
- Working purely on static landing/marketing copy, UI styling, or search filters with no payment, payout, or dispute logic.
- Handling urgent child-safety/sexualization reports (use `minor-guardian-and-child-safety`) or tutor credential verification (use `tutor-verification-and-profiles`).

## Step-by-Step Instructions
1. Read `agent.md` and `docs/imo-prd-v0.3.md` (Sections 1.3, 3.3 `F-08`–`F-13`, 3.4 Screens 8, 11–14, 4.2, and 5.1–5.3). Flag P0 blockers and `[PENDING]` items (Paystack escrow/settlement and fee responsibility, backend/DB/ORM reconciliation) rather than inventing payment or gateway behavior.
2. **Network interruption during payment:** Mobile data drops can interrupt checkout or redirect before the client sees confirmation. Prevent with idempotent checkout requests, double-tap protection, and clear loading/retry states. Never trust client-side success alone; verify payment status, reference, and Naira (`₦`) amount server-side and recover confirmed payments cleanly so students are never double-charged or left with missing booking records.
3. **Missing Paystack webhook:** Delayed or dropped webhooks can leave a paid session unconfirmed or unrecorded in escrow. Prevent with signature verification (`[PENDING]` exact gateway/webhook contract) and durable transaction tracking. Detect and recover via server-side verification and reconciliation checks so callback and webhook arrivals converge to one consistent escrow state.
4. **Duplicate webhook notifications:** Retried webhooks must not double-credit escrow, duplicate commission entries, or re-trigger side effects. Prevent with event/transaction deduplication before mutating state. Detect and recover by safely ignoring already-processed duplicate events while keeping student charges and ledger balances exact.
5. Keep funds in escrow while awaiting completion or while a dispute is open; freeze the 24-hour auto-release timer immediately when a routine dispute is raised within 24 hours of session end (keep Open Question #3 open rather than inventing a rigid rubric).
6. Apply the 20% imo commission and 80% tutor share on completed or retained partial-refund balances (`[ASSUMPTION]`), expose weekly Nigerian bank payout statuses (`[ASSUMPTION]` on schedule/minimum), and route routine disputes within the 3-business-day SLA.

## Done Checklist
- [ ] Network drop, missing webhook, and duplicate webhook handling prevent duplicate student charges, incorrect payment records, and double state transitions.
- [ ] Server-side payment/webhook verification and idempotency follow `agent.md` with no hardcoded secrets or client-only trust.
- [ ] Escrow hold, 24-hour auto-release, dispute freeze, and 3-business-day routine dispute SLA match `docs/imo-prd-v0.3.md`.
- [ ] 20% commission / 80% tutor split and partial-refund assumptions (`[ASSUMPTION]`) are preserved with `[PENDING]` items clearly marked.

## Example
- **Scenario:** A student pays `₦1,500` on a flaky mobile network, the browser drops before redirect, and Paystack sends a webhook followed by a duplicate retry. Server-side verification confirms the `₦1,500` payment once, records a single escrow hold (`₦300` commission / `₦1,200` tutor share upon completion), ignores the duplicate webhook without altering balances, and shows a single confirmed booking so the student is never charged twice.