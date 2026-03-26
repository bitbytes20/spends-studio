# Phase 1: Core Platform & Authentication - Context

**Gathered:** 2026-03-26
**Status:** Ready for planning

<domain>
## Phase Boundary

Establish the local-first security and identity foundation for SpendStack: local profile creation, password-based authentication, trusted-device PIN unlock, encrypted local storage, and immutable audit coverage for core security and data-changing workflows. This phase sets the privacy and trust baseline that later import, analytics, and family features will build on.

</domain>

<decisions>
## Implementation Decisions

### Identity Flow
- **D-01:** Phase 1 uses fully local profiles only. The email field acts as the user's login identity on the device, not as a real email-delivery channel in v1.
- **D-02:** Profile creation must work offline with no dependency on external verification or hosted account services.
- **D-03:** `AUTH-02` and `AUTH-03` should not be planned as network email workflows in Phase 1; downstream planning should interpret them as deferred future-account capabilities, not current local auth requirements.

### Unlock Model
- **D-04:** Password is required after app restart or when the trusted session is no longer valid.
- **D-05:** PIN unlock is allowed only as a quick re-unlock mechanism after the user has already completed full password authentication on that device.
- **D-06:** PIN is a convenience layer, not a replacement identity proof. It must never be the only credential path into a cold-start session.

### Recovery and Reset
- **D-07:** Recovery key is shown once and offered for print/download during setup.
- **D-08:** Recovery key supports destructive reset only: if credentials are lost, the user can wipe encrypted local auth state and start over.
- **D-09:** Recovery does not restore access to existing encrypted finance data. Reset must be explicit, high-friction, and audit logged.

### Credential and Encryption Boundary
- **D-10:** Phase 1 should use full-database encryption as the primary at-rest protection boundary for local finance data.
- **D-11:** Credentials and recovery secrets are stored as hashes only; selected high-sensitivity values may still receive additional field-level protection where practical.
- **D-12:** Original imported statement files are not part of the encrypted-database requirement in Phase 1, but retention behavior and app-managed storage rules must remain enforced.

### Audit and Event Coverage
- **D-13:** User-visible audit history should focus on important business and security events, not low-level internal noise.
- **D-14:** Critical auth and security actions must emit immutable audit events, including profile creation, login success/failure, PIN setup/use, recovery/reset actions, and file-retention cleanup actions.
- **D-15:** Lower-level diagnostics belong in structured internal logs with redaction, linked by correlation IDs where useful, rather than in the main user-facing audit timeline.

### Platform Foundation
- **D-16:** Electron main process owns filesystem, database, and security-sensitive operations; the React renderer stays focused on UI and communicates through explicit IPC boundaries.
- **D-17:** Phase 1 should establish the core schema and package boundaries needed for later identity, audit, parser, and workspace features instead of shipping one-off app scaffolding.

### the agent's Discretion
- Exact crypto primitives and library choices for password hashing, PIN hashing, and database encryption
- Concrete session expiration durations and trusted-device timeout values
- Detailed audit event schema fields and correlation-ID mechanics
- The specific monorepo/package layout used to realize the documented architecture

</decisions>

<canonical_refs>
## Canonical References

**Downstream agents MUST read these before planning or implementing.**

### Project and phase requirements
- `.planning/PROJECT.md` - Product direction, local-first constraints, authentication expectations, and storage/privacy boundaries
- `.planning/REQUIREMENTS.md` - Phase 1 requirement set covering AUTH-01 through AUTH-07 and AUDT-01 through AUDT-05
- `.planning/ROADMAP.md` - Phase 1 goal, success criteria, scope boundary, and delivery sequencing

### Product and technical source docs
- `01_project_brief.md` - Original decision log for local auth, optional PIN unlock, recovery-key behavior, auditability, retention, and logging expectations
- `02_product_requirement_document.md` - Product blueprint for local-first architecture, audit trail, security requirements, Electron layering, and database boundaries
- `03_technical_document.md` - Detailed domain model and technical design covering Identity and Access, AuditEvent design, sensitive-data classification, and security design notes

</canonical_refs>

<code_context>
## Existing Code Insights

### Reusable Assets
- None identified yet - this repository is still in the planning/docs stage for Phase 1

### Established Patterns
- Planning artifacts consistently assume a local-first Electron + React + TypeScript desktop architecture with the main process handling DB/filesystem concerns
- The technical docs already define domain boundaries for Identity and Access, Audit and Diagnostics, and SQLite-backed persistence
- Security docs consistently separate user-visible audit history from structured internal diagnostics with redaction

### Integration Points
- Phase 1 implementation will establish the first concrete packages, schema modules, IPC boundaries, and security services that later phases depend on
- Auth, audit, retention cleanup, and encrypted storage decisions made here must support later import, family workspace, search, and audit UI phases

</code_context>

<specifics>
## Specific Ideas

- Authentication should feel secure without pretending a cloud account exists when it does not
- PIN is meant for trusted-device convenience only, not as an equivalent alternative to primary login
- Recovery is intentionally destructive so the product does not over-promise access recovery to locally encrypted data
- The user-facing audit timeline should emphasize trust-building events users care about, while internal logs carry operational detail

</specifics>

<deferred>
## Deferred Ideas

- Real email verification and email-link password reset flows - future account/sync-capable phase
- Non-destructive account recovery for encrypted local data - future phase if a secure key-management story exists
- Biometrics such as Windows Hello / Touch ID - already deferred in broader project scope

</deferred>

---

*Phase: 01-core-platform-authentication*
*Context gathered: 2026-03-26*
