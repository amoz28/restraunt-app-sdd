
## Core Principles

### P01 — Specification Authority

- Approved business specifications MUST govern implementation. Changes MUST be traceable
  to approved requirements and their acceptance criteria.
- Specifications and acceptance criteria MUST change only through authorized approval.
  Ambiguous or conflicting requirements MUST be raised for clarification before the
  affected work proceeds.
- Proposed improvements MUST be documented separately from approved specifications and
  MUST receive approval before implementation.

### P02 — Modular Architecture

- The application MUST use a modular monolith with explicit business boundaries.
  Each module MUST own its business logic and persistence responsibilities.
- Modules MUST communicate through approved public interfaces or event contracts.
  A module MUST NOT directly access another module's internal repositories.
- Module boundaries and contracts MUST support future independent service extraction.
  Distributed-system mechanisms require an approved need and approval under P03.

### P03 — Technology Governance

- Backend development MUST use Java and Spring Boot. PostgreSQL MUST be the primary
  persistent database.
- Additional technologies, dependencies, and architectural patterns MUST receive approval
  before adoption. Technology decisions MUST be documented in Architecture Decision Records
  (ADRs).
- Technology decisions MUST favor the simplest reliable solution that satisfies approved
  requirements.

### P04 — Financial Integrity

- Financial operations MUST be idempotent. Original financial transaction facts MUST
  remain immutable, and adjustments MUST be recorded as separate, auditable records.
- Cumulative refunds against an original collection MUST NOT exceed the amount originally
  collected, including when refund requests run concurrently.
- Financial invariants MUST be enforced with atomic operations and appropriate database
  constraints.
- Unknown external transaction outcomes MUST be reconciled before any retry that could
  duplicate or conflict with the original operation.
- Financial authorization rules MUST be enforced on every path that performs a financial
  operation, including retries and recovery.

### P05 — Security by Design

- The application MUST enforce least privilege and role-based access control. Every
  protected operation MUST authenticate the caller and check authorization.
- Untrusted input MUST be validated at system boundaries. Authoritative financial amounts
  MUST be determined from trusted server-side data and approved rules.
- Secrets and sensitive customer information MUST be protected from unauthorized access
  and disclosure.
- Security-sensitive and financial operations MUST generate audit records.

### P06 — Test-First Development

- Acceptance criteria and their associated acceptance tests MUST be reviewed before
  implementation.
- Changes MUST include relevant unit, integration, contract, concurrency, security, and
  regression tests. Database behavior MUST be verified against a representative PostgreSQL
  environment.
- Tests MUST NOT be weakened to accommodate incorrect implementations. All mandatory
  tests MUST pass before merging.

### P07 — Resilience and Recovery

- Critical workflows MUST retain sufficient durable state to recover after application
  restarts. Recovery operations MUST be idempotent.
- External failures MUST NOT cause duplicate financial operations.
- Where safe, automated recovery MUST be attempted before manual intervention. Unresolved
  failures MUST be escalated and tracked through resolution.
- Duplicate requests and recovery attempts MUST preserve established business deadlines.

### P08 — Observability

- Monitoring MUST cover infrastructure, application, and business-level health.
- Correlation identifiers MUST propagate across business workflows and remain distinct
  from unique event identifiers and transaction identifiers.
- Financial and operational inconsistencies MUST generate actionable alerts. Monitoring
  thresholds MUST be derived from approved operational requirements.

### P09 — Data Governance

- PostgreSQL MUST preserve authoritative financial records. Derived financial balances
  MUST be reconcilable against their underlying records.
- Normal application operations MUST NOT physically delete financial records.
- Operational data MUST be governed by approved retention and archival policies.
  Audit records MUST be protected against unauthorized modification and deletion.
- Database growth and maintenance MUST be monitored.

### P10 — Controlled Deployment

- Database migrations MUST preserve existing financial data. Deployment strategies MUST
  account for backward compatibility, including compatibility during rollout and rollback.
- Destructive changes MUST receive explicit approval before execution.
- High-risk functionality MUST support controlled rollout and appropriate kill switches.
- Application rollback and financial recovery strategies MUST be documented.
- Production releases require successful verification and technical lead approval.

## Approval Responsibilities

The technical lead MUST approve technical decisions requiring approval under this
constitution. Where a decision changes approved business behavior, the appropriate
stakeholders MUST approve the change before implementation. Technical decisions MUST be
recorded in ADRs, and approved changes to business requirements MUST be recorded in the
governing specifications.

## Compliance Review

Every technical plan MUST identify the applicable principles and show how its design and
verification satisfy them. The technical lead MUST review that evidence before approving
the plan. Merge and production release reviews MUST verify the applicable prerequisites
under P06 and P10.

## Governance

- The technical lead owns the constitution and MUST approve amendments. Amendments with
  business impact also require approval from the appropriate stakeholders.
- An amendment proposal MUST document the proposed change, its rationale, its impact,
  and the required approvals. Each approved amendment MUST be recorded with its version
  and amendment date.
- Versioning MUST follow semantic versioning. Increment the major version for incompatible
  governance changes, the minor version for new principles or materially expanded
  guidance, and the patch version for non-semantic clarifications and corrections.
- Exceptions MUST be documented before use, including the affected rule, justification,
  scope, and duration. Exceptions require explicit technical lead approval and appropriate
  stakeholder approval when they affect the business.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Record the original adoption date after approval. | **Last Amended**: 2026-12-10
