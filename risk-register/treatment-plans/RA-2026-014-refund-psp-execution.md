# RA-2026-014 - Treatment Plan

- Risk: RSK-014 - Refund PSP-execution gap (money movement not yet wired
  to the PSP).
- Owner: Marketplace (engineering).
- Due: at live PSP integration (launch-gating for first real refund).
- Status: Open. Reconciled into the register from the G3 audit; severity
  is an estimate pending owner confirmation.

## Controls already proven

Refunds route only through the payment boundary: 422 gating, reason
mandatory, refundable-status gate, over-refund prevention.

## Remaining actions

1. Wire PSP-side refund execution (Stripe) behind the proven boundary.
2. Re-run the refund money-movement proof and seal evidence under
   audits/gate-evidence/G3-payments/.
3. Owner to set the residual-score target at the next gate review.

## Source evidence

audits/gate-evidence/G3-payments/reports/STEP22C_FINAL_REAUDIT.md;
audits/gate-evidence/G3-payments/G3_DECISION.md (item 5).
