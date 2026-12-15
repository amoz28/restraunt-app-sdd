<!--
Sync Impact Report
Version change: 1.0.0 → 1.0.0 (initial constitution).
Modified principles: P02 Modular Architecture and P06 Testing.
Governance: specified obligations that constitutional exceptions cannot waive.
Added or removed sections: none.
Follow-up TODO: Confirm the technical lead approval date. The previous metadata
listed 2026-12-13 with a note to record the date after approval.
Remove this report before committing the ratified constitution.
-->

# Restaurant Ordering and Payment Management Constitution

## Core Principles

### P01 — Specification Authority

- Approved business specifications MUST govern implementation. Changes MUST be traceable
  to approved requirements and their acceptance criteria. Implementation MUST NOT introduce
  unauthorized business requirements.
- Specifications and acceptance criteria MUST change only through authorized approval.
  Ambiguous or conflicting requirements MUST be resolved before the affected functionality
  is implemented.
- Proposed improvements MUST be documented separately from approved specifications and
  MUST receive approval before implementation.

### P02 — Modular Architecture

- The application MUST use a modular monolith with explicit business boundaries.
  Each module MUST own its business logic, data, and persistence responsibilities.
- Modules MUST communicate through approved public interfaces or event contracts.
  A module MUST NOT directly access another module's internal repositories.
- Module boundaries and contracts MUST support future independent microservice extraction.
  Distributed-system mechanisms require an approved need and approval under P03.
- A module MUST NOT directly access another module's internal persistence tables except
  through an explicitly approved architectural contract.
- Automated architecture tests MUST verify module boundaries where feasible.

### P03 — Technology Governance

- Backend development MUST use Java and Spring Boot. PostgreSQL MUST be the primary
  persistent database.
- Additional technologies, dependencies, and architectural patterns MUST receive approval
  before adoption. Redis, Kafka, Saga orchestration, and recovery leases each require
  separate approval before they can be adopted or mandated. Technology decisions and
  significant architecture decisions MUST be documented in Architecture Decision Records
  (ADRs).
- Technology decisions MUST favor the simplest reliable solution that satisfies approved
  requirements.

### P04 — Financial Integrity

- Financial operations MUST be idempotent. Original financial transaction facts MUST
  remain immutable, and adjustments MUST be recorded as separate, auditable records.
- Cumulative refunds against an original collection MUST NOT exceed the amount originally
  collected, including when refund requests run concurrently.
- Financial reservations MUST be atomic. Financial invariants MUST be enforced with atomic
  operations and appropriate database constraints. Financial calculations MUST use exact
  decimal arithmetic.
- Unknown external transaction outcomes MUST be reconciled before retrying the external operation.
- Financial authorization rules MUST be enforced on every path that performs a financial
  operation, including retries and recovery. Each operation MUST enforce its applicable financial
  approval requirements.

### P05 — Security

- The application MUST enforce least privilege and role-based access control. Every
  protected operation MUST authenticate the caller and check authorization.
- Untrusted input MUST be validated at system boundaries. Authoritative financial amounts
  MUST be determined from trusted server-side data and approved rules.
- Secrets and sensitive customer information MUST be protected from unauthorized access
  and disclosure.
- Security-sensitive and financial operations MUST generate audit records.

### P06 — Testing

- Acceptance criteria and their associated acceptance tests MUST be reviewed before
  implementation.
- Changes MUST include relevant unit, integration, contract, concurrency, security, and
  regression tests. Database behavior MUST be verified against a representative PostgreSQL
  environment.
- Tests MUST NOT be weakened to accommodate incorrect implementations. All mandatory
  tests MUST pass before merging.
- Approved acceptance tests MUST NOT be modified, removed, disabled, or bypassed
  without explicit authorization.
- Passing automated tests alone is insufficient evidence of specification compliance.

### P07 — Resilience

- Critical workflows MUST retain sufficient durable state to recover after application
  restarts. Recovery operations MUST be idempotent.
- External failures MUST NOT cause duplicate financial operations.
- Where safe, automated recovery MUST be attempted before escalation or manual intervention.
  Unresolved failures MUST be escalated and tracked through resolution.
- Duplicate requests and recovery attempts MUST preserve the original incident tracking
  record, service-level agreement (SLA) deadlines, and established business deadlines.

### P08 — Observability

- Monitoring MUST cover infrastructure, application, and business metrics and health.
- Correlation identifiers MUST propagate across business workflows and remain distinct
  from unique event identifiers and transaction identifiers.
- Monitoring MUST detect financial and operational discrepancies and generate actionable
  alerts. Monitoring
  thresholds MUST be derived from approved operational requirements.

### P09 — Data Governance

- PostgreSQL MUST preserve authoritative financial records. Derived financial balances
  MUST be reconciled against their underlying records.
- Normal application operations MUST NOT physically delete financial records.
- Operational data MUST be governed by approved retention and archival policies.
  Audit records MUST be protected against unauthorized modification and deletion.
- Database health, growth, and maintenance MUST be monitored.

### P10 — Deployment Governance

- Database migrations MUST preserve existing financial data. Deployment strategies MUST
  maintain backward compatibility where required, including during rollout and rollback.
- Destructive changes MUST receive explicit approval before execution.
- High-risk functionality MUST support controlled rollout and appropriate kill switches.
- Application rollback and financial recovery strategies MUST be documented.
- Production releases MUST receive technical lead approval after successful verification
  and before deployment.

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
- Constitutional exceptions MUST NOT permit violations of financial integrity, applicable
  legal obligations, security controls protecting financial operations, or the immutability
  of original financial transaction facts.

**Version**: 1.0.0 | **Ratified**: TODO(RATIFICATION_DATE): Record the confirmed date of technical lead approval. | **Last Amended**: 2026-12-13
