# Project Governance

## Specification authority

- Before starting a task, read the [constitution](.specify/memory/constitution.md) and the relevant approved feature specifications and acceptance criteria.
- Use the installed Spec Kit skills for authorized Spec Kit work. Follow the constitution and the approval gates below when using them.
- Obtain explicit technical lead authorization before modifying any approved specification or acceptance criteria. Obtain stakeholder approval for business-impacting changes as required by the constitution.
- Do not invent missing business requirements. Stop the affected work and raise ambiguous or contradictory requirements for clarification before resuming.

## Constitutional compliance

- Follow the constitution throughout the task. Trace implementation and verification to approved requirement IDs and acceptance criteria.
- Every technical plan must identify the applicable constitutional principles and show how the proposed design and verification satisfy them. Submit that evidence for technical lead review.

## Scope control

- Implement only the assigned task. Leave unrelated modules outside the change.
- Obtain approval before introducing technologies, dependencies, or architectural changes. Record technology decisions in Architecture Decision Records as required by the constitution.
- Obtain approval before changing shared contracts.

## Module boundaries

- Keep business logic, data, and persistence under the owning module. Use approved public interfaces or event contracts for cross-module communication.
- Never access another module's internal repositories directly. Access to another module's internal persistence tables requires an explicitly approved architectural contract.
- Use automated architecture tests to verify module boundaries where feasible.

## Suggestions

- Record each proposed improvement in [governance/suggestions.md](governance/suggestions.md). Complete all fields in the register, including the date, affected requirement, and approval status.
- Keep pending suggestions out of implementation.

## Testing

- Review acceptance tests and their approved acceptance criteria before implementing production code.
- Follow test-driven development where applicable.
- Obtain explicit authorization before modifying, removing, disabling, or bypassing approved acceptance tests.
- Never weaken tests or modify approved acceptance criteria to make incorrect code pass. Never suppress failing tests. All mandatory tests must pass before merging.
- Report every test executed and its actual result. Report explicitly when no tests ran.

## Independent implementation verification

- Have a reviewer independent of the implementation compare the actual changes and observed behavior with the approved specification and acceptance criteria before marking implementation complete.
- Require verification evidence for each affected requirement, including review of relevant module boundaries and financial invariants. Passing automated tests alone is insufficient.
- Record discrepancies and any checks that could not be completed. Keep verification pending until discrepancies are resolved and the reviewer has checked the evidence.

## Parallel development

- Work within the assigned Git branch or worktree and respect task and file ownership boundaries.
- Raise proposed shared contract changes for review before making them.
- Obtain authorization before merging into a protected branch.

## Financial safety

- Preserve original financial records and record adjustments separately as required by the constitution.
- Prevent duplicate payments and refunds through idempotent financial operations.
- Enforce financial authorization on every execution path, including retries and recovery.
- Keep cumulative refunds within the amount originally collected, use exact decimal arithmetic, and make financial reservations atomic.
- Reconcile unknown external payment outcomes before retrying the external operation.
- Never execute live financial transactions during development or testing.

## Completion reporting

Every completed task must report:

- Implemented requirement IDs.
- Modified files.
- Tests executed.
- Actual test results.
- Outstanding risks.
- Specification deviations.
- Unapproved recommendations.

## Human approval gates

Obtain explicit human approval before progressing from specification to planning, from planning to implementation, or from implementation to deployment. Apply each gate independently.
