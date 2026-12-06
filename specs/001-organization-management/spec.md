# Feature Specification: Organization Management

**Feature Branch**: `main` (no dedicated feature branch, by user request)

**Created**: 2026-12-06

**Status**: Clarified — ready for technical planning (PD-001 to PD-003 deferred to future increments)

**Input**: User description: "Specify the first functional increment of the Global Employee Onboarding
platform: Organization Management. The platform must allow multiple independent tenants to manage
their organizations and business units. Register a tenant; register an organization belonging to a
tenant; update organization information; list organizations; search organizations by name; retrieve
organization details; activate and deactivate organizations; register business units belonging to an
organization; configure the default language, country, currency and time zone of an organization;
prevent unauthorized access to another tenant's data; record the creation and modification history
of organizations. The system must be internationally adaptable and must not depend on
country-specific registration documents."

## Overview

This increment establishes the structural foundation of the platform: **who the customers are**
(tenants), **who may act inside each customer** (tenant memberships, starting with the initial
Tenant Administrator), **which companies they operate** (organizations), and **how those companies
are divided internally** (business units, registration and querying only). Every later capability
(onboarding workflows, documents, new-hire records) will be scoped to these entities, so their
isolation, authorization, internationalization and audit rules are defined here once and inherited
by everything else.

### Actors

- **User**: a person with a platform account whose identity is authenticated by the platform's
  identity capability (see Dependencies). A user may belong to zero, one or many tenants. Having an
  account grants no access to any tenant's data by itself.
- **Platform Administrator**: operator of the platform. Registers and looks up tenants (basic record only) and manages the
  invitations of their initial Tenant Administrators. Has **no automatic access** to any tenant's
  internal data (organizations, business units, organization history).
- **Tenant Administrator**: a role held by a user **through a membership in a specific tenant**.
  In that tenant, manages organizations and business units and can view organization history.
- **Tenant Reader**: a role held by a user **through a membership in a specific tenant**. In that
  tenant, can list, search and view organizations and business units, but cannot change them.
- **System**: performs automatic actions (e.g., expiring invitations) and is recorded as the actor
  of those actions.

A single user can hold different roles in different tenants (e.g., Tenant Administrator in tenant
A and Tenant Reader in tenant B). Roles never carry over from one tenant to another.

### Hierarchy and cardinality

```text
Tenant (isolation boundary)
 ├── Tenant Membership (0..n)  ── User (each user: 0..n memberships, at most 1 per tenant)
 ├── Invitation (0..n)
 └── Organization (0..n per tenant; each organization belongs to exactly 1 tenant)
      └── Business Unit (0..n per organization; each business unit belongs to exactly 1 organization)
```

## Clarifications

### Session 2026-12-06

- PO decision (multi-tenant membership): A user may belong to multiple tenants; each user–tenant
  membership has its own independent role; every operation runs in the context of a tenant for
  which the user holds an active membership; selecting a tenant grants nothing without such a
  membership; the Platform Administrator has no automatic access to tenant data. Full user and
  membership management is deferred to a future increment.
- PO decision (organization names): Legal and display names are NOT unique. The system detects
  potential duplicates within the same tenant only, alerts before confirming, and lets the
  administrator proceed. Organizations have a system-assigned unique identifier independent of
  their names. Uniqueness of official registration identifiers within a tenant is kept.
- PO decision (cardinality): A tenant has 0..n organizations; an organization belongs to exactly
  one tenant and has 0..n business units; a business unit belongs to exactly one organization.
- PO decision (initial administrator): The Platform Administrator registers a tenant with the
  e-mail address of its initial administrator; an invitation is sent; it can be checked, resent
  and revoked while pending; acceptance requires identity validation and creates a Tenant
  Administrator membership; existing platform accounts can accept; used, expired and revoked
  invitations cannot be accepted; all operations are recorded. Full user management,
  authentication and password recovery are deferred.
- PO decision (inactive organizations): Inactive organizations are available only for consultation
  and reactivation; data, business-unit links and history are preserved; status changes are
  recorded; no history entry is recorded when the status does not change.
- PO decision (deletion): Permanent deletion of organizations is a **pending business decision**
  (PD-001). This increment offers no deletion operation and uses deactivation to phase out use,
  without stating that data must be kept permanently, so future retention, anonymization and
  deletion policies remain possible.
- PO decision (business units): This increment covers only registration and querying of business
  units, with no independent regional configuration. The conceptual model must allow business
  units to later carry their own country, default language, currency, time zone, local working
  calendar and other regional settings.
- PO decision (authentication and authorization): Every protected operation requires an
  authenticated identity; the tenant context is validated and permissions are verified on every
  operation; a tenant identification supplied by the user is never proof of authorization;
  isolation and authorization scenarios are testable from this increment. The authentication
  strategy and technology are chosen during planning.
- PO decision (audit and privacy): Business data may contain personal information; only
  information necessary for auditing is recorded; passwords, tokens, secrets and credentials are
  never recorded; the fields whose previous/new values are recorded are explicitly defined, with
  masking or omission of sensitive values; access to audit history is restricted; business history
  and security events are distinct; future retention policies must remain possible.
- PO decision (performance): 10,000 organizations per tenant, 100 concurrent virtual users, p95
  of at most 1 second for listing and search, 10-minute tests, technical error rate below 1% and
  synthetic data are **provisional laboratory objectives** to be approved during planning, not
  proven capabilities. API, interface and usability testing are distinguished.
- Consistency review (2026-12-06): history ordering and atomicity, field-level audit policy,
  international code validation rules and concurrency rules were made explicit; the claim that
  organization data contains no personal data was removed; the permissions matrix was corrected.
- Q: Must the verified e-mail of the accepting user match the invited e-mail address? (FR-012)
  → A: Yes. The authenticated user's verified e-mail address must match the invited address.
- Q: May the Platform Administrator issue a new Tenant Administrator invitation for a tenant that
  already has an active Tenant Administrator? (FR-007) → A: No. Administrative recovery
  procedures will be specified later (PD-003).
- PO corrections (final review): invitation validity stays at 7 days (FR-005); immutable fields
  are explicit, including the organization identifier and its tenant (FR-023, FR-030); duplicate
  detection is advisory and aligned with concurrency (FR-026, SC-005); free-text audit content is
  minimized (FR-050); the invitation's tenant name and role are shown only for a valid invitation
  (FR-010); acceptance cannot create a duplicate membership or escalate an existing one (FR-011);
  Platform Administrators get basic tenant lookup (FR-059, FR-044). PD-001 and PD-002 remain
  deferred.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Register a tenant and invite its initial administrator (Priority: P1)

A Platform Administrator registers a new customer as a tenant and provides the e-mail address of
the person who will be its first Tenant Administrator. The system sends that person an access
invitation. The Platform Administrator can follow the invitation's status and resend or revoke it
while it is pending.

**Why this priority**: Nothing else can exist without a tenant, and a tenant is unusable until
someone can administer it.

**Independent Test**: Register a tenant with an initial administrator e-mail, confirm the tenant
exists with no organizations and one Pending invitation; resend it and confirm the old link no
longer works; revoke it and confirm it can no longer be accepted.

**Acceptance Scenarios**:

1. **Given** an authenticated Platform Administrator, **When** they register tenant "Acme Group"
   with identifier "acme-group" and initial administrator e-mail "ana@acme.example", **Then** the
   tenant is created with status Active and zero organizations, an invitation in state Pending is
   created and sent to that address, and history entries record the tenant creation and the
   invitation creation, in that order.
2. **Given** a tenant with identifier "acme-group" already exists, **When** a Platform
   Administrator registers another tenant with identifier "ACME-Group", **Then** the registration
   is rejected because the identifier is already in use (comparison ignores case).
3. **Given** a registration without an initial administrator e-mail, or with a syntactically
   invalid e-mail, **When** it is submitted, **Then** it is rejected and the field is identified.
4. **Given** a Pending invitation, **When** the Platform Administrator checks it, **Then** they see
   its state, the invited e-mail, creation, last-send and expiry dates, number of sends, and the
   last delivery outcome.
5. **Given** a Pending invitation, **When** the Platform Administrator resends it, **Then** a new
   invitation link is sent, the expiry is renewed, every previously sent link stops working, the
   invitation remains Pending, and a history entry is recorded.
6. **Given** a Pending invitation, **When** the Platform Administrator revokes it, **Then** its
   state becomes Revoked, its links stop working, and a history entry is recorded.
7. **Given** an invitation in state Accepted, Expired or Revoked, **When** the Platform
   Administrator tries to resend or revoke it, **Then** the action is rejected; for an Expired or
   Revoked invitation they may issue a new invitation for the tenant instead (subject to FR-007).
8. **Given** a tenant without an active Tenant Administrator that already has a Pending
   invitation, **When** a new invitation is issued for it, **Then** the previous one is revoked
   automatically (at most one Pending invitation per tenant), and the revocation entry is recorded
   before the new invitation's creation entry.
9. **Given** a tenant that already has an active Tenant Administrator, **When** the Platform
   Administrator tries to issue a new invitation for it, **Then** the action is rejected and no
   invitation is created.
10. **Given** an authenticated Tenant Administrator or Tenant Reader, **When** they attempt to
    register a tenant, look up tenants or manage invitations, **Then** the action is denied and a
    security event is recorded.
11. **Given** the invitation e-mail cannot be delivered, **When** delivery fails, **Then** the
    invitation remains Pending, the failure is visible in its status, and it can be resent.
12. **Given** several registered tenants, **When** the Platform Administrator lists or searches
    them by name or identifier, **Then** each result shows only name, identifier, status, creation
    date, whether it has an active Tenant Administrator and the state of its latest invitation —
    never its organizations, business units or organization history.

---

### User Story 2 - Accept the invitation and become Tenant Administrator (Priority: P1)

The invited person opens the invitation, proves their identity through the platform's identity
capability (signing in with an existing account or creating one), and accepts. They become a Tenant
Administrator of that tenant.

**Why this priority**: Completes the path from an empty tenant to a usable one; without it no one
can register organizations.

**Independent Test**: Accept a Pending invitation with an authenticated identity and confirm a
Tenant Administrator membership exists; then attempt to reuse, accept an expired and accept a
revoked invitation and confirm all are refused.

**Acceptance Scenarios**:

1. **Given** a Pending, unexpired invitation, **When** the invitee authenticates and accepts,
   **Then** the invitation becomes Accepted, a membership with role Tenant Administrator is created
   for that user in that tenant, and history entries record the acceptance and the membership
   creation.
2. **Given** an invitee who already has a platform account (e.g., is a Tenant Reader in another
   tenant), **When** they sign in and accept, **Then** a new membership is added for this tenant and
   their memberships in other tenants are unchanged.
3. **Given** an invitee without a platform account, **When** they open the invitation, **Then** they
   are directed to create an account through the identity capability and can accept afterwards
   while the invitation is still Pending and unexpired.
4. **Given** the latest link of a Pending, unexpired invitation, **When** it is opened without
   authentication, **Then** only the tenant name and the offered role are shown, and acceptance
   requires authentication; **Given** a link that is unknown, superseded, or belongs to an
   Accepted, Expired or Revoked invitation, **When** it is opened, **Then** a generic "invitation
   invalid or no longer available" message is shown without the tenant name or role.
5. **Given** an Accepted invitation, **When** its link is used again by anyone, **Then** it is
   refused and no membership is created or changed.
6. **Given** a Pending invitation whose validity period has passed, **When** acceptance is
   attempted, **Then** it is refused, the invitation is shown as Expired, and the invitee is told
   to request a new invitation.
7. **Given** a Revoked invitation, or a link superseded by a resend, **When** acceptance is
   attempted, **Then** it is refused.
8. **Given** an invitation sent to "ana@acme.example", **When** a user whose verified e-mail is
   "bruno@acme.example" (or whose e-mail is not verified) attempts to accept it, **Then** it is
   refused, the invitation stays Pending, and a security event is recorded; **When** a user whose
   verified e-mail is "Ana@Acme.example" accepts, **Then** it succeeds (comparison ignores case).
9. **Given** a user who already holds a membership in the invitation's tenant (in any role or
   status), **When** they attempt to accept, **Then** it is refused, no second membership is
   created, their existing role is not changed, the invitation stays Pending, and a security event
   is recorded.
10. **Given** any refused acceptance, **When** the refusal message is shown, **Then** it reveals no
    tenant data beyond what FR-010 allows.
11. **Given** the Platform Administrator who issued the invitation, **When** the invitation is
    accepted by the invitee, **Then** the Platform Administrator gains no membership and still
    cannot view the tenant's organizations.

---

### User Story 3 - Register an organization with its regional defaults (Priority: P1)

A Tenant Administrator registers an organization (a company or legal entity the tenant operates),
providing its names, country, default language, default currency and default time zone. If a
similar organization already exists in the same tenant, the system warns them before confirming.

**Why this priority**: The organization is the core entity of this increment and the anchor for all
future onboarding; together with US1–US2 it forms the minimum viable product.

**Independent Test**: As a Tenant Administrator, register an organization with all required data
and retrieve it by its identifier; register a second one with the same name, confirm the warning
appears and that proceeding creates a second, distinct organization.

**Acceptance Scenarios**:

1. **Given** a Tenant Administrator acting in tenant "Acme Group", **When** they register
   organization "Acme Brasil Ltda." with country BR, language pt-BR, currency BRL and time zone
   America/Sao_Paulo, **Then** the organization is created in "Acme Group" with status Active, a
   system-assigned unique identifier, and a creation history entry.
2. **Given** a registration with country PT, language en, currency USD and time zone
   Europe/Lisbon, **When** it is submitted, **Then** it is accepted, because language, currency and
   time zone are independent of the country.
3. **Given** a registration with codes entered in a different letter case (e.g., country "br",
   language "PT-br"), **When** it is submitted, **Then** it is accepted and stored in canonical form
   ("BR", "pt-BR").
4. **Given** a registration that omits any of legal name, display name, country, default language,
   default currency or default time zone, **When** it is submitted, **Then** it is rejected and the
   missing fields are identified.
5. **Given** a registration with an unknown or withdrawn country, language, currency or time zone
   code, **When** it is submitted, **Then** it is rejected and the invalid field is identified.
6. **Given** tenant "Acme Group" already has an organization (active or inactive) whose legal or
   display name is "Acme Brasil", **When** an administrator of the same tenant submits a new
   organization named "acme  brasil", **Then** before anything is saved the system shows a
   potential-duplicate warning listing the matching organizations of this tenant (names, status,
   country), and the administrator can cancel or confirm.
7. **Given** the potential-duplicate warning, **When** the administrator confirms, **Then** a new
   organization with its own distinct identifier is created, and its creation history entry records
   that the duplicate warning was shown and acknowledged; **When** the administrator cancels,
   **Then** nothing is saved and no history entry is created.
8. **Given** the administrator saw a warning listing one match, **When** another matching
   organization is created by someone else before they confirm, **Then** on confirmation the check
   is repeated and the updated warning is shown again for a new confirmation.
9. **Given** tenant "Beta Corp" has an organization named "Acme Brasil", **When** an administrator
   of tenant "Acme Group" registers "Acme Brasil", **Then** no warning is shown and nothing about
   "Beta Corp" is revealed.
10. **Given** an organization in the same tenant already holds registration identifier
    (type "CNPJ", issuing country BR, value "12.345.678/0001-90"), **When** another organization in
    that tenant is registered with the same identifier, **Then** it is rejected (hard rule, not a
    warning); the same identifier in a different tenant is accepted.
11. **Given** a registration with no registration identifiers at all, **When** it is submitted,
    **Then** it is accepted, because no country-specific document is mandatory.

---

### User Story 4 - Act only when authenticated and within an authorized tenant (Priority: P1)

Every protected operation requires an authenticated identity and runs in the context of one
tenant. A user who belongs to several tenants works in one tenant at a time, with that tenant's
role, and never sees or affects data of a tenant where they have no membership. Naming a tenant in
a request is never enough to gain access.

**Why this priority**: Tenant isolation and authorization are non-negotiable (Constitution,
Principle I). A single leak would invalidate the platform's value and trust; they must be verified
from the first increment.

**Independent Test**: Create a user who is Tenant Administrator in tenant A and Tenant Reader in
tenant B, plus tenant C where they have no membership; perform every operation of this increment
unauthenticated and in each tenant context, and confirm results match the permissions matrix and
that tenant C is unreachable.

**Acceptance Scenarios**:

1. **Given** no authenticated identity, **When** any protected operation is attempted, **Then** it
   is refused without revealing any data, and no change is made.
2. **Given** a user who is Tenant Administrator in A and Tenant Reader in B, **When** they act in
   tenant A, **Then** they can register and change organizations of A; **When** they act in tenant
   B, **Then** they can only read organizations of B.
3. **Given** that user acting in tenant A, **When** they list or search organizations, **Then**
   only tenant A organizations are returned, never B's, even though they belong to B.
4. **Given** that user, **When** they select or name tenant C (where they hold no membership) in
   any request, **Then** access is refused, no data of C is returned, and a security event is
   recorded.
5. **Given** a user acting in tenant A, **When** they request details, history or business units of
   an organization of B or C by its identifier, or attempt to update, (de)activate or add a
   business unit to it, **Then** the system responds exactly as for a non-existent identifier and
   nothing changes.
6. **Given** a user acting in tenant B as Tenant Reader, **When** they attempt any change in B,
   **Then** the action is denied, even though they are Tenant Administrator in A.
7. **Given** any refused cross-tenant or unauthorized attempt, **When** it occurs, **Then** a
   security event is recorded with actor reference, tenant context, target reference, attempted
   action, outcome and UTC timestamp.
8. **Given** a Platform Administrator without any tenant membership, **When** they try to list or
   view the organizations of any tenant, **Then** the action is denied.
9. **Given** a user whose membership in tenant A is no longer active (set up by test fixture),
   **When** they perform any operation in tenant A, **Then** it is refused, even if they selected
   tenant A earlier.

---

### User Story 5 - List, search and view organizations (Priority: P2)

Tenant users browse their organizations, find one by name and open its details.

**Why this priority**: Required for daily use once organizations exist, but builds on US3.

**Independent Test**: With a tenant holding several organizations (active and inactive, including
two with the same name), list them, search by partial name and open one, confirming results and
details.

**Acceptance Scenarios**:

1. **Given** a tenant with 3 active and 1 inactive organization, **When** a tenant user lists
   organizations without a filter, **Then** the 3 active ones are shown sorted by display name;
   **When** they filter by "all" or "inactive", **Then** the corresponding set is shown.
2. **Given** organizations "São Paulo Serviços" and "Sao Luis Holding", **When** a user searches
   for "sao", **Then** both are returned (case- and accent-insensitive, partial match on legal or
   display name).
3. **Given** two organizations named "Acme Brasil" in the same tenant, **When** they appear in a
   list or search, **Then** each is shown with enough distinguishing data (country, status,
   registration identifiers if any) to tell them apart.
4. **Given** a search with no matches, **When** it is executed, **Then** an empty result with a
   clear "no organizations found" message is shown.
5. **Given** a tenant with more organizations than fit on one page, **When** a user lists them,
   **Then** results are paginated and the total count is shown.
6. **Given** an organization, **When** a tenant user opens its details, **Then** they see its
   identifier, names, registration identifiers, country, default language, currency and time
   zone, status, its business units, and when and by whom it was created and last modified.

---

### User Story 6 - Update organization information and regional defaults (Priority: P2)

A Tenant Administrator corrects or changes an active organization's data, including its default
language, country, currency and time zone.

**Why this priority**: Data changes over time (rebranding, relocation); without updates errors
could only be fixed by re-creation.

**Independent Test**: Update an organization's display name and time zone, then retrieve it and
its history, confirming the new values and a modification entry listing the before/after values
according to the audit policy.

**Acceptance Scenarios**:

1. **Given** an active organization, **When** a Tenant Administrator changes its display name and
   default time zone, **Then** the changes are saved and one history entry records the actor, UTC
   timestamp, changed fields and their previous and new values.
2. **Given** a name change that matches another organization's name in the same tenant, **When** it
   is submitted, **Then** the potential-duplicate warning is shown and the administrator can cancel
   or confirm; confirming saves the change and records the acknowledgment in history.
3. **Given** an update that adds a registration identifier already held by another organization of
   the same tenant, **When** it is submitted, **Then** it is rejected and nothing changes.
4. **Given** an update that changes a registration identifier value, **When** it is saved, **Then**
   the history entry records the previous and new values masked (FR-050).
5. **Given** two administrators editing the same organization, **When** the second saves after the
   first has already saved, **Then** the second save is rejected with a message that the
   organization was changed in the meantime, and the first change is preserved.
6. **Given** an update that changes no values, **When** it is submitted, **Then** no history entry
   is created.
7. **Given** a Tenant Reader in that tenant, **When** they attempt any update, **Then** the action
   is denied.
8. **Given** an active organization, **When** an update attempts to change its identifier, owning
   tenant, creation date or creator, **Then** the update is rejected and nothing changes.

---

### User Story 7 - Activate and deactivate organizations (Priority: P2)

A Tenant Administrator deactivates an organization the tenant no longer operates, and can
reactivate it later, without losing its data, business units or history.

**Why this priority**: Deactivation is the only way to phase out an organization in this increment
(permanent deletion is a pending business decision).

**Independent Test**: Deactivate an organization; verify it is hidden from the default list,
viewable with its business units and history, not editable, and blocks new business units;
reactivate it and verify normal behavior returns.

**Acceptance Scenarios**:

1. **Given** an active organization, **When** a Tenant Administrator deactivates it with an optional
   reason, **Then** the interface advises not to include personal data in the reason, its status
   becomes Inactive, and a history entry records actor, timestamp, previous and new status, and
   reason (FR-050).
2. **Given** an inactive organization, **When** a tenant user opens it, **Then** its data, business
   units and history (history for Tenant Administrators only) are shown unchanged, clearly marked
   as Inactive.
3. **Given** an inactive organization, **When** anyone tries to update its data or add a business
   unit, **Then** the action is rejected with a message that the organization is inactive and must
   be reactivated first.
4. **Given** an inactive organization, **When** a Tenant Administrator reactivates it, **Then** its
   status becomes Active with all previous data and business units intact, and a history entry is
   recorded.
5. **Given** an organization already in the requested status, **When** the same status change is
   requested, **Then** the system reports that no change was needed and creates no history entry.
6. **Given** a Tenant Reader, **When** they attempt to deactivate or reactivate, **Then** the action
   is denied.

---

### User Story 8 - Register and query business units (Priority: P3)

A Tenant Administrator registers business units (e.g., "Engineering", "Finance – LATAM") under an
organization; tenant users list them and view their details. Business units have no regional
configuration of their own in this increment.

**Why this priority**: Adds structure inside organizations; valuable, but onboarding can start at
organization level.

**Independent Test**: Register two business units under an active organization and confirm they
appear in the organization's details and business-unit list, and that each can be retrieved by its
identifier.

**Acceptance Scenarios**:

1. **Given** an active organization, **When** a Tenant Administrator registers business unit
   "Engineering", **Then** it is created under that organization with its own identifier and a
   history entry is recorded on the organization.
2. **Given** an organization already has business unit "Engineering", **When** another
   "engineering" is registered in the same organization, **Then** it is rejected as a duplicate;
   **When** "Engineering" is registered in a different organization, **Then** it is accepted.
3. **Given** an inactive organization, **When** a business unit is registered under it, **Then**
   the registration is rejected.
4. **Given** an organization, **When** a tenant user lists its business units, **Then** all of
   them are shown sorted by name.
5. **Given** a business unit, **When** a tenant user views its details, **Then** they see its
   identifier, name, code, organization, and creation date and creator; no regional settings of
   its own are offered (the organization's defaults apply).

---

### User Story 9 - View organization history (Priority: P3)

A Tenant Administrator reviews the creation and modification history of an organization to answer
"who changed what, and when?".

**Why this priority**: History is recorded from US3 onward (P1 obligation); viewing it is a
separate, lower-priority capability.

**Independent Test**: Create, update, deactivate and reactivate an organization and add a business
unit; then view its history and confirm exactly five entries in the correct order, with values
shown according to the audit policy.

**Acceptance Scenarios**:

1. **Given** an organization with several changes, **When** a Tenant Administrator of its tenant
   views its history, **Then** entries are shown newest first in the order they were recorded,
   each with action, actor, timestamp (displayed in the viewer's time zone) and changed values
   (masked or omitted per FR-050).
2. **Given** two entries with the same timestamp, **When** history is shown, **Then** their order
   follows the order in which they were recorded (FR-047).
3. **Given** any user, including administrators, **When** they attempt to edit or delete a history
   entry, **Then** no such capability exists.
4. **Given** a Tenant Reader or a Platform Administrator, **When** they request an organization's
   history, **Then** access is denied.

---

### Edge Cases

- **Unicode and long names**: Names containing non-Latin scripts (e.g., "株式会社アクメ",
  "Акме ООО"), diacritics or apostrophes are accepted and searchable; names longer than 200
  characters or composed only of whitespace are rejected. Leading/trailing whitespace is removed
  before validation.
- **Look-alike names**: "Acme  Brasil" (double space), "ACME BRASIL" and "Acme Brasíl" are treated
  as matches for the potential-duplicate warning (spaces collapsed, case and accents ignored); they
  are never blocked.
- **Same name, different organizations**: Two or more organizations in the same tenant may share
  legal and/or display name; they are always distinguished by their system-assigned identifier.
- **Retired names**: A new organization may use the name of an inactive organization of the same
  tenant; the potential-duplicate warning lists the inactive one, so the administrator can choose
  to reactivate it instead.
- **Registration identifier formatting**: Identifier values are compared after trimming and
  ignoring case, so "gb12345678" and "GB12345678" with the same type and issuing country are the
  same identifier.
- **Code case and canonical form**: Codes entered in any letter case are accepted and stored in
  canonical form (country upper case; language tag in BCP 47 canonical casing; currency upper
  case; IANA time zone with its canonical spelling).
- **Withdrawn codes**: A country, language, currency or time-zone code that is no longer valid
  (e.g., a withdrawn currency or a deprecated time-zone alias) is rejected for new values;
  organizations already holding such a value keep it and display a warning until updated.
- **Unusual combinations are valid**: A combination such as country JP, currency USD, time zone UTC
  is accepted; the system does not infer or enforce combinations.
- **Concurrent creation with the same name**: The duplicate check is advisory, not a lock. Two
  administrators submitting the same new name at the same moment may both succeed without either
  seeing the other's organization in a warning (names are not unique); both creations are recorded
  in history, and the duplicates are visible afterwards in list and search.
- **Concurrent creation with the same registration identifier or business-unit name**: exactly one
  succeeds; the other is rejected.
- **Concurrent edit and status change**: An update and a deactivation (or two status changes)
  submitted on the same version of an organization are subject to the same conflict rule (FR-031):
  the later one is rejected.
- **Business unit added while the organization is being deactivated**: the organization's status
  at the moment the business unit is saved decides; if it is inactive by then, the registration is
  rejected.
- **Concurrent acceptance, resend or revocation of an invitation**: exactly one of the operations
  takes effect; the invitation ends in a single, consistent state and the other operations are
  refused.
- **Invitation accepted at the expiry boundary**: acceptance is valid only if completed before the
  expiry instant (UTC); otherwise it is refused as Expired.
- **Invitation link forwarded to another person**: refused, because the recipient's verified
  e-mail does not match the invited address (FR-012).
- **Invitee already linked to the tenant**: acceptance is refused; an invitation never creates a
  second membership or changes an existing role (FR-011). Role changes belong to future membership
  management.
- **Tenant without administrator**: A tenant whose invitation expired or was revoked remains Active
  with zero memberships; only a new invitation can give it an administrator.
- **Tenant whose administrator is no longer available**: Not recoverable through invitations in
  this increment (FR-007); administrative recovery is deferred (PD-003).
- **Invalid invitation link**: An unknown, superseded or no-longer-Pending link shows a generic
  message and reveals neither tenant name nor role (FR-010).
- **Forged tenant context**: A request that names a tenant the user has no active membership in
  (e.g., by editing a tenant identifier in a link) is refused as unauthorized.
- **Identifier guessing**: Requests using guessed references to other tenants' records produce the
  same response as non-existent references; organization and business-unit identifiers are not
  sequential or guessable.
- **History cannot be recorded**: If the history entry for a change cannot be recorded, the change
  itself is not applied and the user is told to retry.
- **User in many tenants**: A user with memberships in several tenants never sees combined results
  across tenants; switching tenants changes both visible data and permissions.
- **Empty tenant**: A tenant with no organizations shows an empty list with guidance to register
  the first organization.
- **Inactive tenant**: Tenant deactivation is out of scope for this increment; all tenants are
  Active.

## Requirements *(mandatory)*

### Functional Requirements

**Tenants and initial administrator invitation**

- **FR-001**: The system MUST allow a Platform Administrator to register a tenant with a name, a
  unique identifier (case-insensitive) and the e-mail address of its initial administrator.
- **FR-002**: The system MUST allow only Platform Administrators to register tenants and to manage
  initial-administrator invitations.
- **FR-003**: On tenant registration, the system MUST create an invitation in state Pending and send
  it to the given e-mail address.
- **FR-004**: The system MUST manage invitations through the states and transitions below; no other
  transition is allowed. Accepted, Expired and Revoked are final states.

  | From    | Event                                                               | To       |
  |---------|---------------------------------------------------------------------|----------|
  | —       | Created (at tenant registration, or as a new invitation)            | Pending  |
  | Pending | Resent (new link, renewed expiry)                                   | Pending  |
  | Pending | Accepted by a valid authenticated identity before expiry            | Accepted |
  | Pending | Validity period passes                                              | Expired  |
  | Pending | Revoked by the Platform Administrator, or replaced by a new invitation | Revoked  |

- **FR-005**: Invitations MUST be valid for 7 days (168 hours) from their last send; resending
  restarts this period.
- **FR-006**: Each invitation MUST be usable only once and only through its most recently sent
  link; links MUST stop working when the invitation leaves Pending or is resent.
- **FR-007**: The Platform Administrator MAY issue a new invitation only for a tenant that has no
  active Tenant Administrator membership; otherwise the system MUST reject it. A tenant MUST have
  at most one Pending invitation at a time; issuing a new one revokes the previous one.
  Administrative recovery for tenants whose administrators are unavailable is deferred (PD-003).
- **FR-008**: The system MUST allow the Platform Administrator to view each invitation's state,
  invited e-mail, creation, last-send and expiry dates, number of sends and last delivery outcome.
- **FR-009**: The system MUST allow the Platform Administrator to resend or revoke a Pending
  invitation, and MUST reject resend or revoke for invitations in a final state.
- **FR-010**: Opening the latest link of a Pending, unexpired invitation MUST show only the tenant
  name and the offered role, even without authentication; any other link (unknown, superseded,
  or of an Accepted, Expired or Revoked invitation) MUST show a generic "invitation invalid or no
  longer available" message revealing neither. Acceptance MUST require an authenticated identity,
  supporting both existing platform accounts and newly created ones.
- **FR-011**: On acceptance, the system MUST create a membership with role Tenant Administrator for
  the accepting user in the invitation's tenant, leaving the user's other memberships unchanged. If
  the user already holds a membership in that tenant (any role or status), acceptance MUST be
  refused: no second membership is created and the existing role is not changed.
- **FR-012**: The system MUST accept an invitation only when the authenticated user's e-mail
  address is verified by the identity capability and matches the invited e-mail address, compared
  after trimming and ignoring case. Otherwise acceptance MUST be refused, the invitation MUST stay
  Pending, and a security event MUST be recorded.
- **FR-013**: Issuing, sending, resending, revoking or completing an invitation MUST NOT give the
  Platform Administrator any membership in, or access to the internal data of, the tenant.
- **FR-014**: Concurrent acceptance, resend and revocation of the same invitation MUST result in
  exactly one effective operation and a single consistent final state.
- **FR-059**: The system MUST allow a Platform Administrator to list registered tenants (paginated,
  sorted by name), search them by partial name or identifier, and view a tenant's basic record:
  name, identifier, status, creation date and creator, whether it has an active Tenant
  Administrator, and its invitations (FR-008). This lookup MUST NOT expose the tenant's
  organizations, business units, organization history or any count or summary of them.

**Authentication, tenant context and authorization**

- **FR-015**: Every protected operation MUST require an authenticated identity; requests without one
  MUST be refused without revealing data. All operations of this feature are protected except
  opening an invitation link as described in FR-010.
- **FR-016**: The system MUST allow a user to hold memberships in multiple tenants, at most one per
  tenant, each with its own role (Tenant Administrator or Tenant Reader).
- **FR-017**: Every operation on tenant data MUST be performed in the context of exactly one tenant,
  and the system MUST validate on every operation that the authenticated user holds an active
  membership in that tenant.
- **FR-018**: A tenant identification supplied by the user (selection, link, request content) MUST
  NOT be treated as proof of authorization; access MUST be decided solely from the authenticated
  identity's active membership in that tenant.
- **FR-019**: The system MUST verify on every operation that the membership's role permits the
  operation (FR-044); permissions MUST NOT be assumed from an earlier selection or operation.
- **FR-020**: The system MUST never combine data from several tenants in a single result, even for
  users who belong to all of them.
- **FR-021**: The Platform Administrator role MUST NOT grant access to any tenant's organizations,
  business units or organization history.

**Organizations**

- **FR-022**: The system MUST allow a Tenant Administrator to register an organization within the
  current tenant, with legal name, display name, country, default language, default currency and
  default time zone (all required) and zero or more registration identifiers (optional).
- **FR-023**: The system MUST assign each organization a unique identifier that does not depend on
  its names and cannot be guessed or derived from other organizations' identifiers. The following
  are immutable once the organization is created: its identifier, its owning tenant, its creation
  timestamp and its creator. Likewise, a business unit's identifier, owning organization, creation
  timestamp and creator are immutable.
- **FR-024**: The system MUST validate codes as follows, accepting any letter case and storing the
  canonical form: country — an officially assigned ISO 3166-1 alpha-2 code; language — a
  well-formed IETF BCP 47 tag whose language subtag is registered and not deprecated; currency — an
  active ISO 4217 alphabetic code; time zone — a canonical IANA time zone identifier. Values not
  meeting these rules MUST be rejected for new values (existing values are kept; see Edge Cases).
- **FR-025**: The system MUST allow language, currency and time zone to be chosen independently
  of the country.
- **FR-026**: Before saving a new organization, or a change to an organization's legal or display
  name, the system MUST check for potential duplicates among the current tenant's organizations
  (all statuses) per BR-003 and, if any are found, MUST show a warning listing them and require the
  administrator to confirm or cancel. The check is advisory, not a lock: it considers the
  organizations existing when the check runs; it MUST be repeated on confirmation and, if the set
  of matches has changed, the updated warning MUST be shown again. Simultaneous submissions that
  cannot see each other may both be saved without a warning.
- **FR-027**: The potential-duplicate check MUST consider only the current tenant's organizations
  and MUST NOT reveal any information about other tenants.
- **FR-028**: When the administrator confirms despite the warning, the system MUST save the change
  and record in its history entry that the warning was shown and acknowledged; when they cancel,
  nothing MUST be saved or recorded.
- **FR-029**: The system MUST reject any registration or update that would give two organizations of
  the same tenant the same registration identifier (BR-005).
- **FR-030**: The system MUST allow a Tenant Administrator to update the editable fields of an
  active organization — legal name, display name, country, default language, default currency,
  default time zone and registration identifiers — and MUST reject any attempt to change the
  immutable fields of FR-023. Status changes only through FR-035.
- **FR-031**: The system MUST detect conflicting concurrent changes to the same organization
  (updates and status changes alike) and reject the later one without losing the earlier one.
- **FR-032**: The system MUST allow tenant users to list the current tenant's organizations,
  paginated, sorted by display name, filterable by status (Active by default, Inactive, All), with
  the total count.
- **FR-033**: The system MUST allow tenant users to search the current tenant's organizations by
  partial legal or display name, case- and accent-insensitively.
- **FR-034**: The system MUST allow tenant users to retrieve an organization's full details,
  including its identifier, business units and created/last-modified actor and timestamp.
- **FR-035**: The system MUST allow a Tenant Administrator to deactivate an active organization
  (with an optional reason of up to 500 characters) and to reactivate an inactive organization.
- **FR-036**: For an inactive organization the system MUST allow only viewing (data, business units,
  history per FR-044) and reactivation, and MUST reject edits and new business units.
- **FR-037**: The system MUST NOT offer permanent deletion of organizations in this increment.

**Business units (registration and querying only)**

- **FR-038**: The system MUST allow a Tenant Administrator to register a business unit with a name
  and an optional code under an organization of the current tenant that is active at the moment the
  business unit is saved; each business unit receives its own unique, non-guessable identifier.
- **FR-039**: The system MUST allow tenant users to list an organization's business units sorted by
  name.
- **FR-040**: The system MUST allow tenant users to retrieve a business unit's details (identifier,
  name, code, organization, creation date and creator).
- **FR-041**: Business units MUST NOT have regional settings of their own in this increment; the
  organization's defaults apply to them (BR-006).

**Isolation and security events**

- **FR-042**: The system MUST respond to requests for records of a tenant other than the current one
  exactly as for non-existent records, without revealing their existence.
- **FR-043**: The system MUST record a security event for every refused unauthenticated,
  unauthorized, cross-tenant or invalid invitation-acceptance attempt (FR-051 defines content).
- **FR-044**: The system MUST enforce the permissions below; anything not listed as allowed is
  denied. Tenant roles apply only within the tenant of the membership that grants them.

| Action                                                    | Platform Admin | Tenant Admin (that tenant) | Tenant Reader (that tenant) |
|-----------------------------------------------------------|:--------------:|:--------------------------:|:---------------------------:|
| Register tenant                                           | ✅             | —                          | —                           |
| List / search / view tenants (basic record, FR-059)       | ✅             | —                          | —                           |
| Issue / view / resend / revoke invitations                | ✅             | —                          | —                           |
| View tenant and invitation history                        | ✅             | —                          | —                           |
| Register / update / (de)activate organization             | —              | ✅                         | —                           |
| List / search / view organizations                        | —              | ✅                         | ✅                          |
| Register business unit                                    | —              | ✅                         | —                           |
| List / view business units                                | —              | ✅                         | ✅                          |
| View organization history                                 | —              | ✅                         | —                           |
| View security events                                      | —              | —                          | —                           |

  Accepting an invitation is not role-based: only the authenticated user satisfying FR-011 and
  FR-012 may accept a Pending invitation. Security events are not viewable through this feature; access to them will be
  defined in a future increment and restricted to authorized security personnel.

**Business history and audit**

- **FR-045**: The system MUST record a business history entry for: tenant creation; invitation
  creation, send, resend, revocation, expiry and acceptance; membership creation; organization
  creation, update, deactivation and reactivation; and business-unit registration. Each entry
  contains the action, the subject (record reference), actor reference (or "System"), UTC
  timestamp, and for updates the changed fields per FR-050.
- **FR-046**: A change and its history entry MUST be recorded together: if the history entry cannot
  be recorded, the change MUST NOT be applied.
- **FR-047**: History entries MUST have an unambiguous order per subject: each entry carries its
  UTC timestamp and its position in the recording sequence, so entries with identical timestamps
  are still ordered as they were recorded. When one action causes several entries (e.g., tenant
  creation and invitation creation; automatic revocation and new invitation), they are recorded in
  the causal order described in the acceptance scenarios.
- **FR-048**: The system MUST NOT record a history entry for an update or status change that changes
  nothing, nor for a cancelled duplicate warning.
- **FR-049**: No user MAY modify or delete history entries or security events.
- **FR-050**: Business history MUST record previous and new values only as defined below:

  | Data                                                         | Recorded in business history                  |
  |--------------------------------------------------------------|-----------------------------------------------|
  | Tenant name, tenant identifier                               | Full previous/new values                      |
  | Organization legal name, display name                        | Full previous/new values (may contain personal names; protected by access restriction) |
  | Country, default language, default currency, default time zone, status | Full previous/new values            |
  | Registration identifier type and issuing country             | Full previous/new values                      |
  | Registration identifier value                                | Masked: only the last 4 characters visible    |
  | Deactivation reason (optional free text, max 500 characters) | Stored once, in the deactivation entry only (see below) |
  | Business unit name and code                                  | Full values                                   |
  | Invited e-mail address                                       | Masked (e.g., "a***@acme.example")            |
  | Membership role                                              | Full value                                    |
  | Actor                                                        | User reference only, no copy of name or e-mail |
  | Invitation links or tokens, passwords, secrets, credentials  | Never recorded                                |

  The deactivation reason is the only free-text content in audit records. The interface MUST
  advise users not to include personal data in it; it MUST NOT be copied into security events,
  application logs, analytics or notifications; and it MUST be within scope of the future
  retention and anonymization policy (PD-002). No other audit field accepts free text; system
  messages and error details MUST NOT be stored as free text in audit records.

- **FR-051**: Security events MUST be kept separate from business history and contain only: actor
  reference (if authenticated), tenant context claimed, target reference, attempted action,
  outcome and UTC timestamp — no field values of the target record and none of the never-recorded
  items of FR-050.
- **FR-052**: Passwords, tokens, invitation links, secrets and credentials MUST NOT be written to
  business history, security events, application logs or analytics.
- **FR-053**: The system MUST allow a Tenant Administrator to view an organization's history, newest
  first, with timestamps displayed in the viewer's time zone, and a Platform Administrator to view
  tenant and invitation history; no other access to business history is provided.
- **FR-054**: Business history and security events MUST be organized so that future retention
  policies (deletion or anonymization by age, tenant or subject) can be applied without altering
  the remaining entries.

**Internationalization and privacy**

- **FR-055**: The system MUST NOT require any country-specific registration document or format to
  register or update an organization.
- **FR-056**: The system MUST accept names in any Unicode script.
- **FR-057**: All user-facing messages of this feature, including invitation messages, MUST be
  translatable (no fixed-language text).
- **FR-058**: The invited e-mail address MUST be shown in full only to Platform Administrators (to
  manage the invitation) and to the invitee.

### Business Rules

- **BR-001 – Tenant as isolation boundary**: Every organization belongs to exactly one tenant for
  its whole life and cannot be moved to another tenant. A tenant may have zero or more
  organizations.
- **BR-002 – Per-tenant memberships**: A user may belong to multiple tenants through memberships,
  at most one per tenant. Each membership carries its own role, independent of the user's roles in
  other tenants. Access to a tenant's data exists only through an authenticated identity with an
  active membership in that tenant. The Platform Administrator role grants no membership in any
  tenant. An invitation can only create a new membership; it never duplicates or changes an
  existing one.
- **BR-003 – Names are not identifiers; duplicates are warned, not blocked**: Legal and display
  names may repeat within and across tenants. Each organization is identified by its
  system-assigned identifier. When a new or renamed organization's legal or display name matches,
  after trimming, collapsing internal spaces and ignoring case and accents, the legal or display
  name of another organization of the same tenant (any status), the system warns before confirming;
  the administrator may proceed.
- **BR-004 – Business unit ownership**: Every business unit belongs to exactly one organization;
  an organization may have zero or more business units. A business unit's name is unique within its
  organization (same normalization as BR-003).
- **BR-005 – Generic, unique registration identifiers**: A registration identifier consists of an
  identifier type (free text, e.g., "CNPJ", "EIN", "VAT", "Company Number"), an issuing country and
  a value. No identifier type is mandatory, and no country-specific format validation is applied in
  this increment. The combination (type, issuing country, value), compared after trimming and
  ignoring case, is unique within a tenant across all statuses. It is not checked across tenants.
- **BR-006 – Regional defaults and future inheritance**: An organization's country, language,
  currency and time zone are defaults that apply to its business units and to future features. In
  this increment business units have no regional settings of their own. The model must allow a
  future business-unit setting (country, language, currency, time zone, local working calendar,
  other regional settings) to override the organization default; the effective value would then be
  the business unit's own setting if present, otherwise the organization's.
- **BR-007 – Inactive means consult-and-reactivate only**: An inactive organization keeps its data,
  business-unit links and history, and remains visible (when filtered). Its data cannot be edited
  and no business units can be added until it is reactivated.
- **BR-008 – Deletion pending decision**: This increment provides no permanent deletion of
  organizations; deactivation is the mechanism to phase out use. This does not imply permanent
  storage: retention, anonymization and deletion policies are a pending business decision (PD-001)
  and the model must not prevent them.
- **BR-009 – Audit records are append-only for users**: No user can edit or remove business history
  entries or security events. Removal or anonymization may only happen under a future approved
  retention policy.
- **BR-010 – UTC storage**: All timestamps are recorded in UTC and displayed in the viewer's time
  zone.
- **BR-011 – Invitations are single-use, time-bound and personal**: An invitation can be accepted
  once, only while Pending and within 7 days of its last send, only through its latest link, only
  by an authenticated user whose verified e-mail matches the invited address, and only by a user
  not already linked to the tenant.
- **BR-013 – Initial administrator only**: Initial-administrator invitations can be issued only
  for tenants with no active Tenant Administrator. Administrative recovery is deferred (PD-003).
- **BR-012 – Minimum necessary audit data**: Audit records contain only what is needed to answer
  who did what, when and to which record; sensitive values are masked or omitted per FR-050.

### Key Entities

- **Tenant**: An independent customer of the platform and the boundary of data isolation.
  Attributes: name, unique identifier, status (Active), creation date and creator. Has 0..n
  organizations, 0..n memberships and 0..n invitations.
- **User**: A person with a platform account and an authenticated identity provided by the identity
  capability. Has 0..n tenant memberships. Holds no tenant data access by itself.
- **Tenant Membership**: The association between one user and one tenant, carrying the role in that
  tenant (Tenant Administrator or Tenant Reader), status (Active; other statuses deferred), creation
  date and origin (e.g., the accepted invitation).
- **Invitation**: An offer for a person, identified by e-mail address, to become Tenant
  Administrator of a tenant. Attributes: tenant, invited e-mail, role offered (Tenant
  Administrator), state (Pending, Accepted, Expired, Revoked), created/last-sent/expiry dates,
  number of sends, last delivery outcome, issuer, accepting user (when Accepted).
- **Organization**: A company or legal entity operated by a tenant. Attributes: system-assigned
  unique identifier, legal name, display name, country (headquarters / primary country), default
  language, default currency, default time zone, registration identifiers, status
  (Active/Inactive), created/last-modified actor and timestamp. Belongs to exactly one tenant; has
  0..n business units and history entries. Identifier, owning tenant, creation timestamp and
  creator are immutable (FR-023). Names may contain personal data (e.g., sole proprietors).
- **Registration Identifier**: A generic, country-agnostic official identifier of an organization:
  type, issuing country, value. Belongs to one organization; unique within the tenant. Its value
  may be personal data in some jurisdictions (e.g., a sole proprietor's tax number).
- **Business Unit**: An internal division of an organization (department, division, region).
  Attributes: unique identifier, name, optional code, creation date and creator. Belongs to exactly
  one organization. No regional settings of its own in this increment; designed to receive them
  later (BR-006).
- **Regional Settings** *(conceptual)*: The set of locale-related defaults (country, language,
  currency, time zone; in future also a local working calendar and other regional settings) that an
  organization defines and that a business unit may later override.
- **Business History Entry**: An immutable record of a business action on a tenant, invitation,
  membership, organization or business unit: action, subject, actor reference, UTC timestamp,
  sequence position, changed fields per the audit policy (FR-050), optional reason,
  duplicate-warning acknowledgment when applicable.
- **Security Event**: A separate, immutable record of a refused unauthenticated, unauthorized,
  cross-tenant or invalid acceptance attempt (FR-051).

## Dependencies

- **Identity capability (required; strategy and provider not selected)**: Every protected
  operation, including invitation acceptance, requires the platform to authenticate the user and
  supply a stable user reference and a verified e-mail address, for both existing and newly
  created accounts. Account creation, sign-in, multi-factor authentication and password recovery
  are provided by this capability and are out of scope here. The authentication strategy and
  technology will be determined during planning; this specification depends only on the
  capability. The capability MUST indicate whether the e-mail address is verified (FR-012); an
  unverified address cannot accept invitations. Until it exists, isolation and authorization
  tests use test identities.
- **E-mail delivery capability (required; provider not selected)**: Needed to send invitations and
  to report delivery outcome (delivered / failed).
- **Future user and membership management feature**: Inviting further users, assigning or changing
  roles, and suspending or removing memberships depend on a later increment; this increment only
  creates the initial Tenant Administrator membership.
- **Reference data**: Current lists of ISO 3166-1, ISO 4217, BCP 47 language subtags and IANA time
  zones are needed for validation and must be kept up to date.

## Pending Decisions

- **PD-001 – Permanent deletion of organizations**: Whether and when organizations (and their
  business units and history) may be permanently deleted or anonymized, and under which retention
  periods. Owner: Product Owner. To be reviewed before tenant offboarding or retention features are
  specified.
- **PD-002 – Retention of audit and invitation data**: Retention periods for business history,
  security events and invited e-mail addresses of Expired or Revoked invitations (Constitution,
  Principle I). To be decided with PD-001.
- **PD-003 – Administrative recovery**: How a tenant regains an administrator when its only Tenant
  Administrator is unavailable (FR-007, BR-013). Deferred to a future increment, together with
  user and membership management.

PD-001, PD-002 and PD-003 are deferred to future increments and do not block planning of this
increment; the model must not prevent their later adoption.

## Success Criteria *(mandatory)*

### Measurable Outcomes

Verification types: **API tests** exercise operations directly (functional, isolation,
authorization and load tests); **interface tests** exercise the same journeys through the user
interface; **usability tests** measure real users completing tasks. Performance figures below are
**provisional laboratory objectives** to be approved during planning; they are targets to be
verified, not proven capabilities.

**Functional, isolation and audit (API tests)**

- **SC-001**: 100% of cross-tenant access attempts in the isolation test suite (every operation of
  this feature, against another tenant's records and from tenants where the user has no membership)
  are refused and indistinguishable from requests for non-existent records.
- **SC-002**: 100% of unauthenticated requests and of requests naming a tenant without an active
  membership are refused, with no data returned and no change made; 0 Platform Administrator
  tenant lookups expose organization data.
- **SC-003**: For users with memberships in multiple tenants, 100% of operations in the test suite
  apply exactly the role of the current tenant's membership.
- **SC-004**: 100% of acceptance attempts with used, superseded, expired or revoked invitations,
  with an unverified or non-matching e-mail, or by a user already linked to the tenant are
  refused, and none creates or changes a membership; 0 invalid links reveal the tenant name or
  role.
- **SC-005**: In sequential test runs, 100% of registrations or renames whose normalized name
  matches an organization of the same tenant that existed when the check ran display the
  potential-duplicate warning; 0% display information from other tenants. Simultaneous
  submissions are excluded by design (FR-026).
- **SC-006**: 100% of the operations listed in FR-045 produce exactly one corresponding history
  entry in the correct order; 0 entries are produced for no-change or cancelled requests; 0
  history entries, security events or logs contain passwords, tokens, invitation links or unmasked
  values that FR-050 requires to be masked.
- **SC-007**: Organizations can be registered for any officially assigned ISO 3166-1 country
  without providing any country-specific document.

**Provisional performance objectives (API load tests, synthetic data)**

- **SC-008**: With synthetic data of 10,000 organizations in one tenant and 100 concurrent virtual
  users over a 10-minute test, the 95th percentile response time of organization listing and
  name search is at most 1 second, and the technical error rate is below 1%.

**Interface tests**

- **SC-009**: All P1 and P2 journeys (US1–US7) pass end to end through the interface with
  synthetic data, including the duplicate warning, inactive-organization restrictions and
  cross-tenant refusal messages; interface-level timing targets will be set during planning.

**Usability tests**

- **SC-010**: A Tenant Administrator can register a complete organization in under 2 minutes on
  first attempt.
- **SC-011**: A Platform Administrator can register a tenant and send its initial invitation in
  under 2 minutes, and an invitee can accept it within 5 minutes of opening it (excluding account
  creation time in the identity capability).
- **SC-012**: 90% of users find a target organization by name on their first search attempt.

**Privacy**

- **SC-013**: No personal data field is mandatory in this feature other than the invited e-mail
  address.

## Assumptions

- **User and membership management beyond the initial administrator is out of scope**: inviting
  further users, assigning or changing roles, suspending or removing memberships, and Tenant Reader
  onboarding will be specified in a future increment. For testing this increment, other
  memberships may be set up by test fixtures.
- **Tenants are registered by the platform operator**, not through customer self-service sign-up.
- **Tenant update, deactivation and deletion** are out of scope for this increment.
- **Business units are flat** (no sub-units); only registration, listing and viewing are in scope.
  Business unit update, deactivation and own regional settings are deferred (model prepared, see
  BR-006).
- **Organization country** means the primary/headquarters country; multi-country presence will be
  expressed later through business units or locations.
- **Country-specific identifier validation** (e.g., check digits for a national company number)
  is deferred; when added, it must be configured per jurisdiction (Constitution, Principle II).
- **Potential-duplicate matching** uses normalized exact name matching (BR-003); fuzzy or phonetic
  matching may be added later without changing the warn-then-confirm behavior.
- **Invitation validity** of 7 days is a default chosen for this increment and may be made
  configurable later.
- **Business data may contain personal data** (e.g., organization names of sole proprietors,
  registration identifiers equal to personal tax numbers); it is protected by tenant isolation,
  role-based access and the audit policy of FR-050.
- **Performance objectives are provisional** (SC-008) and will be confirmed or revised during
  planning.
- **Scale reference**: up to 10,000 organizations per tenant and 500 business units per
  organization for this increment's targets.
