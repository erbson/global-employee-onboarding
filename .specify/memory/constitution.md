<!--
Sync Impact Report
==================
Version change: (unversioned template) → 1.0.0
Bump rationale: Initial ratification — all placeholders replaced with concrete governance content.

Modified principles (template slot → adopted title):
  - [PRINCIPLE_1_NAME] → I. Privacy & Data Protection by Design (NON-NEGOTIABLE)
  - [PRINCIPLE_2_NAME] → II. Jurisdiction-Aware Compliance
  - [PRINCIPLE_3_NAME] → III. Test-First, Spec-Traceable Development (NON-NEGOTIABLE)
  - [PRINCIPLE_4_NAME] → IV. Internationalization & Accessibility
  - [PRINCIPLE_5_NAME] → V. Auditability & Observability
Added principles:
  - VI. Simplicity & Justified Complexity (template allows more principles than five)
Added sections:
  - Security & Compliance Requirements ([SECTION_2_NAME])
  - Development Workflow & Quality Gates ([SECTION_3_NAME])
  - Governance (filled)
Removed sections: none

Templates requiring updates:
  - .specify/templates/plan-template.md      ✅ no change needed (reads constitution at runtime
                                                for its "Constitution Check" gate)
  - .specify/templates/spec-template.md      ✅ no change needed
  - .specify/templates/tasks-template.md     ✅ no change needed
  (Per command scope, dependent templates are not modified here.)

Deferred TODOs: none. Principles were derived from the project name/domain because no
explicit input was supplied; review and amend as the product scope and stack are defined.
-->

# Global Employee Onboarding Constitution

## Core Principles

### I. Privacy & Data Protection by Design (NON-NEGOTIABLE)

Employee onboarding handles highly sensitive personal data (identity documents, tax and bank
details, addresses, health and dependent information). Therefore:

- Every feature MUST collect only the personal data strictly required for its stated purpose;
  each personal-data field MUST be documented in the spec with its purpose and legal basis.
- Personal data MUST be encrypted in transit (TLS 1.2+) and at rest.
- Access to personal data MUST follow least privilege, enforced server-side with role- and
  scope-based authorization (e.g., an HR user sees only employees in their assigned entities).
- Every personal-data category MUST have a defined retention period and a deletion/anonymization
  path; data subject requests (access, correction, deletion, export) MUST be supportable.
- Personal data MUST NOT appear in logs, error messages, analytics events, URLs, or test fixtures;
  tests MUST use synthetic data.
- Data residency requirements of each jurisdiction MUST be respected when choosing storage
  location and third-party processors.

**Rationale**: A breach or misuse of onboarding data causes direct harm to employees and exposes
the organization to regulatory penalties (GDPR, LGPD, CCPA and equivalents).

### II. Jurisdiction-Aware Compliance

Onboarding rules differ per country (and sometimes per state, region, or legal entity).

- Country-specific rules (required documents, forms, validation formats, deadlines, statutory
  notices) MUST be modeled as configuration or data keyed by jurisdiction, not hard-coded in
  business logic.
- Every jurisdiction rule MUST reference its source (law, regulation, or internal policy) and the
  date it was last verified.
- Adding or changing a jurisdiction MUST NOT require changes to the core onboarding workflow.
- When no rule exists for a jurisdiction, the system MUST fail safe (block or flag for manual
  HR review) rather than apply another country's defaults.

**Rationale**: Hard-coded country logic does not scale globally and makes legal changes risky
and slow to ship.

### III. Test-First, Spec-Traceable Development (NON-NEGOTIABLE)

- Every functional requirement and acceptance scenario in a spec MUST map to at least one
  automated test.
- Tests MUST be written and observed failing before the implementation that makes them pass
  (Red-Green-Refactor).
- Contract tests MUST cover every external interface (APIs, HRIS/payroll integrations, identity
  providers, document-verification services).
- Each jurisdiction rule set MUST have tests covering its required fields and validations.
- A change MUST NOT be merged with failing or skipped tests unless the skip is tracked with an
  issue and an owner.

**Rationale**: Onboarding errors (missed documents, wrong tax forms) have legal and human
consequences; traceable tests are the evidence that requirements are met.

### IV. Internationalization & Accessibility

- All user-facing text MUST be externalized for translation; no user-facing string literals in
  code.
- Dates, numbers, currencies, names, and addresses MUST be handled locale-aware, supporting
  Unicode names and non-Western name and address structures.
- Time-sensitive deadlines MUST be stored in UTC and displayed in the user's time zone.
- User interfaces MUST meet WCAG 2.1 Level AA.

**Rationale**: A global onboarding product serves new hires in many languages, locales, and
abilities; excluding any of them defeats its purpose.

### V. Auditability & Observability

- Every create, update, delete, approval, and access of an employee's onboarding record or
  personal data MUST produce an immutable audit entry (who, what, when, from where, why where
  applicable) without copying the sensitive values themselves.
- Services MUST emit structured logs, metrics, and traces with correlation IDs across
  service and integration boundaries.
- Failures in external integrations MUST be visible (alerts or dashboards) and retriable without
  data loss or duplication (idempotent operations).

**Rationale**: Compliance audits, incident response, and support for stuck onboardings all
depend on a reliable record of what happened.

### VI. Simplicity & Justified Complexity

- Start with the simplest design that satisfies the spec (YAGNI); no speculative abstractions,
  services, or configuration options.
- Any added complexity (new service, new datastore, new framework, deviation from these
  principles) MUST be recorded with its justification in the plan's Complexity Tracking section.
- Prefer well-maintained, widely adopted dependencies; each new dependency MUST be justified.

**Rationale**: Simple systems are easier to secure, audit, and adapt to new jurisdictions.

## Security & Compliance Requirements

- Authentication MUST use the organization's identity provider (SSO / OIDC / SAML) for internal
  users; new-hire access MUST use expiring, single-purpose invitations with MFA where supported.
- Secrets MUST be stored in a secrets manager; secrets MUST NOT be committed to the repository.
- Uploaded documents MUST be malware-scanned, type- and size-validated, and stored outside any
  publicly accessible location.
- Dependencies MUST be scanned for known vulnerabilities in CI; critical and high findings MUST
  be fixed or formally risk-accepted before release.
- Third-party processors receiving personal data MUST be documented with the data shared and the
  applicable data processing agreement.
- Features that introduce a new category of personal data or a new jurisdiction MUST include a
  privacy impact note in their spec.

## Development Workflow & Quality Gates

- All work follows the Spec Kit flow: specify → clarify (as needed) → plan → tasks → implement.
  The plan's Constitution Check MUST pass (or violations MUST be justified) before tasks are
  generated.
- All changes go through pull requests with at least one approving review; changes touching
  personal data handling, authorization, or jurisdiction rules MUST be reviewed with these
  principles explicitly checked.
- CI MUST pass before merge: build, lint/format, automated tests, dependency vulnerability scan,
  and secret scanning.
- Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`, ...).
- The `main` branch MUST remain releasable; work happens on feature branches.

## Governance

- This constitution supersedes all other development practices for this project. Where another
  document conflicts with it, the constitution prevails until amended.
- Amendments are made via pull request that updates this file, includes a Sync Impact Report,
  states the version bump rationale, and lists any migration needed for existing features.
- Versioning follows semantic versioning:
  - MAJOR: removal or backward-incompatible redefinition of a principle or governance rule.
  - MINOR: a new principle or section, or materially expanded guidance.
  - PATCH: clarifications, wording, and typo fixes with no semantic change.
- Compliance review: every plan MUST include a Constitution Check, and every pull request review
  MUST verify compliance with the applicable principles. Unjustified violations block merge.
- The constitution MUST be reviewed at least every six months, and whenever the
  technology stack or the set of supported jurisdictions changes significantly.

**Version**: 1.0.0 | **Ratified**: 2026-12-06 | **Last Amended**: 2026-12-06
