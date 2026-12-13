# Project Governance

## Specification authority

- Before starting a task, read the [constitution](.specify/memory/constitution.md) and the relevant approved feature specifications and acceptance criteria.
- Use the installed Spec Kit skills for authorized Spec Kit work. Follow the constitution and the approval gates below when using them.
- Obtain explicit technical lead authorization before modifying any approved specification or acceptance criteria. Obtain stakeholder approval for business-impacting changes as required by the constitution.
- Do not invent missing business requirements. Stop the affected work and raise ambiguous or contradictory requirements for clarification before resuming.

## Scope control

- Implement only the assigned task. Leave unrelated modules outside the change.
- Obtain approval before introducing technologies, dependencies, or architectural changes. Record technology decisions in Architecture Decision Records as required by the constitution.
- Obtain approval before changing shared contracts.

## Suggestions

- Record each proposed improvement in [governance/suggestions.md](governance/suggestions.md). Include a suggestion ID, affected requirement, existing problem, proposed improvement, benefits, risks, estimated implementation impact, and approval status.
- Keep pending suggestions out of implementation.

## Testing

- Review acceptance tests and their approved acceptance criteria before implementing production code.
- Follow test-driven development where applicable.
- Never modify approved acceptance criteria to make incorrect code pass. Never suppress failing tests.
- Report every test executed and its actual result. Report explicitly when no tests ran.

## Parallel development

- Work within the assigned Git branch or worktree and respect task and file ownership boundaries.
- Raise proposed shared contract changes for review before making them.
- Obtain authorization before merging into a protected branch.

## Financial safety

- Preserve original financial records and record adjustments separately as required by the constitution.
- Prevent duplicate payments and refunds through idempotent financial operations.
- Enforce financial authorization on every execution path, including retries and recovery.
- Reconcile unknown external payment outcomes before any retry that could duplicate or conflict with the original operation.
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
