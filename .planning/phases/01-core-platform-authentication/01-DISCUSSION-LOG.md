# Phase 1: Core Platform & Authentication - Discussion Log

> **Audit trail only.** Do not use as input to planning, research, or execution agents.
> Decisions are captured in CONTEXT.md - this log preserves the alternatives considered.

**Date:** 2026-03-26
**Phase:** 1-Core Platform & Authentication
**Areas discussed:** Identity flow, Unlock model, Recovery and reset, Encryption and audit boundary

---

## Identity Flow

| Option | Description | Selected |
|--------|-------------|----------|
| Fully local profiles only | Email acts as local username; no real email verification/reset in v1 | x |
| Hybrid-ready | Local auth now, but Phase 1 still includes real email verification/reset flows | |
| Local-first with deferred verification | Signup works offline now; verification/reset reinterpreted for later | |

**User's choice:** Fully local profiles only (recommended default selected by the agent with user approval)
**Notes:** Keeps Phase 1 aligned with local-first, offline-capable identity instead of inventing cloud-style email infrastructure before it exists.

---

## Unlock Model

| Option | Description | Selected |
|--------|-------------|----------|
| Password after restart | PIN only works after prior full authentication on a trusted device/session | x |
| PIN after restart | PIN can unlock immediately after restart once configured on device | |
| Password only | No PIN support in Phase 1 | |

**User's choice:** Password after restart; PIN only for quick re-unlock (recommended default selected by the agent with user approval)
**Notes:** Preserves convenience without letting PIN become the sole proof for a cold-start session.

---

## Recovery and Reset

| Option | Description | Selected |
|--------|-------------|----------|
| Destructive reset only | Recovery key wipes encrypted local auth/data state and starts fresh | x |
| Restore access | Recovery key restores access without wiping finance data | |
| Password reset only | Recovery key resets password while preserving encrypted data | |

**User's choice:** Destructive reset only (recommended default selected by the agent with user approval)
**Notes:** Matches the project brief's "required to reset encrypted local data" wording and avoids over-promising recoverability for local-only encryption.

---

## Encryption and Audit Boundary

| Option | Description | Selected |
|--------|-------------|----------|
| Full-database encryption | Full DB encryption plus hashed credentials, user-visible audit for important events | |
| Field-level encryption only | Selective encryption with broad user-visible audit coverage | |
| Layered encryption boundary | Full-database encryption plus selected field-level protection, user-visible critical audit and internal diagnostic logs | x |

**User's choice:** Layered encryption boundary (recommended default selected by the agent with user approval)
**Notes:** Gives Phase 1 a strong privacy baseline while keeping user-facing audit focused and routing lower-level details into redacted diagnostics.

---

## the agent's Discretion

- Exact library choices for database encryption and credential hashing
- Concrete trusted-session timeout and unlock expiration behavior
- Detailed audit schema design and internal log structure

## Deferred Ideas

- Real email verification and email-link reset flows
- Non-destructive recovery for encrypted local data
- Biometrics support in a later phase
