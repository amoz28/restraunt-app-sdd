# Risk Register

Likelihood ratings and owner roles are provisional. All entries are open for review.
The mitigation proposals require approval before adoption. Where a proposal refers to a
constitutional control, the constitution governs that control.

## RISK-001 — Administrator exemption from manual refund approval

- **Description:** An administrator exemption could allow a refund to proceed without the manual approval that would otherwise apply. The existence and scope of any exemption require confirmation against the approved policy.
- **Proposed likelihood:** Medium
- **Impact:** High. Unauthorized or erroneous refunds could cause financial loss and weaken accountability.
- **Proposed mitigation:** Review whether the exemption is necessary. If approved, restrict its scope, review its use independently, and verify that financial authorization and audit records cover exempt refunds.
- **Proposed owner:** Refund policy owner
- **Status:** Open, pending review

## RISK-002 — Duplicate payments and refunds

- **Description:** Duplicate requests, concurrent processing, or retries after uncertain outcomes could repeat a charge or refund.
- **Proposed likelihood:** High
- **Impact:** High. Customers could be charged twice or refunds could exceed the original collection.
- **Proposed mitigation:** Verify idempotency and cumulative refund limits under concurrent requests, retries, and duplicate provider events.
- **Proposed owner:** Payments engineering lead
- **Status:** Open, pending review

## RISK-003 — Concurrent inventory reservations and overselling

- **Description:** Concurrent requests could reserve the same available stock and leave accepted orders unfulfillable.
- **Proposed likelihood:** Medium
- **Impact:** High. Orders may need to be cancelled or refunded, disrupting restaurant operations.
- **Proposed mitigation:** Evaluate atomic reservations against the approved inventory rules and verify behavior under concurrent requests.
- **Proposed owner:** Inventory engineering lead
- **Status:** Open, pending review

## RISK-004 — Delayed payment confirmations

- **Description:** A delayed confirmation could leave an order's payment state unresolved while an applicable deadline continues to run.
- **Proposed likelihood:** Medium
- **Impact:** High. Fulfilment may be delayed or staff may act on an incorrect payment status.
- **Proposed mitigation:** Evaluate alerts against approved timing requirements and verify that reconciliation preserves the original deadlines.
- **Proposed owner:** Payments operations lead
- **Status:** Open, pending review

## RISK-005 — Unauthorized AI specification changes

- **Description:** An AI-assisted change could alter an approved requirement or acceptance criterion without the required authorization.
- **Proposed likelihood:** Medium
- **Impact:** High. The altered specification could drive unauthorized implementation and invalidate acceptance evidence.
- **Proposed mitigation:** Review specification diffs against the approved baseline and require evidence of authorization for changes to approved material.
- **Proposed owner:** Technical lead
- **Status:** Open, pending review

## RISK-006 — Uncontrolled database growth

- **Description:** Growth in operational and audit data could consume storage faster than expected.
- **Proposed likelihood:** Medium
- **Impact:** High. Database performance, backups, and recovery could degrade.
- **Proposed mitigation:** Review growth trends and capacity against approved thresholds. Evaluate archival under approved retention policies while preserving authoritative financial records.
- **Proposed owner:** Database operations lead
- **Status:** Open, pending review

## RISK-007 — External payment provider failures

- **Description:** Provider downtime, errors, or timeouts could leave external payment outcomes unknown.
- **Proposed likelihood:** Medium
- **Impact:** High. Payments or refunds may remain unresolved, and premature retries could repeat a transaction.
- **Proposed mitigation:** Exercise provider failure scenarios, verify recovery and reconciliation before retry, and review escalation criteria for unresolved outcomes.
- **Proposed owner:** Payments engineering lead
- **Status:** Open, pending review

## RISK-008 — Inconsistent derived financial balances

- **Description:** Processing or calculation errors could cause derived balances to diverge from authoritative financial records.
- **Proposed likelihood:** Medium
- **Impact:** High. Incorrect balances could affect refund decisions and financial reporting.
- **Proposed mitigation:** Review reconciliation coverage and discrepancy alerts. Exercise recovery while preserving original transaction facts.
- **Proposed owner:** Financial operations lead
- **Status:** Open, pending review

## RISK-009 — Unsafe database migrations and rollbacks

- **Description:** A migration or rollback could corrupt financial records or make deployed application versions incompatible with the database.
- **Proposed likelihood:** Medium
- **Impact:** High. Data loss, downtime, or failed financial recovery could result.
- **Proposed mitigation:** Rehearse upgrades and rollbacks against representative data, verify record preservation and required compatibility, and review recovery evidence before release.
- **Proposed owner:** Release engineering lead
- **Status:** Open, pending review

## RISK-010 — Specification drift

- **Description:** Implementation, tests, and approved specifications could diverge over time, even as automated tests continue to pass.
- **Proposed likelihood:** Medium
- **Impact:** High. Changes could satisfy outdated tests while violating current requirements.
- **Proposed mitigation:** Review requirement traceability independently against the approved baseline and check that implementation evidence covers each affected acceptance criterion.
- **Proposed owner:** Quality assurance lead
- **Status:** Open, pending review
