# Phase 1: Core Platform & Authentication - Research

**Researched:** 2026-03-26
**Domain:** Electron desktop foundation, local authentication, encrypted SQLite, append-only audit
**Confidence:** MEDIUM

<user_constraints>
## User Constraints (from CONTEXT.md)

### Locked Decisions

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

### Claude's Discretion
- Exact crypto primitives and library choices for password hashing, PIN hashing, and database encryption
- Concrete session expiration durations and trusted-device timeout values
- Detailed audit event schema fields and correlation-ID mechanics
- The specific monorepo/package layout used to realize the documented architecture

### Deferred Ideas (OUT OF SCOPE)
- Real email verification and email-link password reset flows - future account/sync-capable phase
- Non-destructive account recovery for encrypted local data - future phase if a secure key-management story exists
- Biometrics such as Windows Hello / Touch ID - already deferred in broader project scope
</user_constraints>

<phase_requirements>
## Phase Requirements

| ID | Description | Research Support |
|----|-------------|------------------|
| AUTH-01 | User can sign up with email and password | Local-only profile creation flow, Argon2id hashing, encrypted DB bootstrap, renderer-to-main IPC boundary |
| AUTH-02 | User receives email verification after signup | Treat as deferred future-account behavior per D-03; Phase 1 should not implement network email delivery |
| AUTH-03 | User can reset password via email link | Treat as deferred future-account behavior per D-03; Phase 1 uses destructive recovery reset instead |
| AUTH-04 | User session persists across app restart | Trusted-device session token stored via Electron `safeStorage`, with password required when trust expires |
| AUTH-05 | User can log out from any screen | Global auth/session service exposed through explicit preload API; logout clears memory session and trusted unlock state |
| AUTH-06 | Optional PIN unlock for quick access | Warm-unlock only, backed by PIN hash plus device-bound secret wrapper; never valid for cold start |
| AUTH-07 | Recovery key system for data reset | One-time recovery key generation, hash-only storage, explicit destructive reset workflow, audit coverage |
| AUDT-01 | Log all data changes with timestamp | Append-only `audit_events` table with UTC timestamps and workflow correlation IDs |
| AUDT-02 | Record action, previous value, new value | Minimal before/after JSON snapshots for business-relevant changes only |
| AUDT-03 | Track source of each change | `source_type`, actor, module, and correlation ID fields on every audit event |
| AUDT-05 | Immutable audit event storage | No update/delete codepath, optional hash-chain tamper evidence, separate diagnostics logs for mutable operational detail |
</phase_requirements>

## Summary

Phase 1 should be planned as a security kernel, not as a UI scaffold. The stable architecture is Electron main process for database/filesystem/security work, preload for a narrow typed bridge, and React renderer for presentation only. Electron's own security guidance explicitly recommends context isolation, sandboxing, preload-mediated APIs, and sender validation for IPC; that matches the phase decisions already locked in project context.

The core design choice is key management, not just hashing. Because Phase 1 requires full-database encryption and also allows warm PIN re-unlock, the database key should be a random application key, not the raw password. The most workable model is: password verifies identity via Argon2id hash and unwraps the database key for cold start; trusted-device state stores a device-bound wrapped form of that key via Electron `safeStorage`; PIN only re-enables that warm path after prior full authentication. This is an inference from the locked decisions plus Electron `safeStorage` capabilities, so it is MEDIUM confidence but is the cleanest design that satisfies all constraints simultaneously.

The main implementation risk is native-module packaging. Any SQLite driver with encryption support is a native module in Electron land, and Electron's docs are explicit that native modules must be rebuilt for Electron ABI compatibility. The current machine has Node/npm but does not have Windows build tools (`msbuild`, `cmake`, MSVC). Planning must therefore include a Wave 0 smoke build that proves the chosen encrypted SQLite driver installs, rebuilds, launches, and packages on Windows before the auth domain work proceeds.

**Primary recommendation:** Use Electron Forge 7.11.1 with the stable webpack path, React 19, TypeScript 6, Drizzle ORM over `better-sqlite3-multiple-ciphers`, Argon2id for password/PIN/recovery hashing, Electron `safeStorage` for trusted-device secrets, and append-only audit plus separate structured diagnostics logs.

## Standard Stack

### Core
| Library | Version | Purpose | Why Standard |
|---------|---------|---------|--------------|
| `@electron-forge/cli` | `7.11.1` (verified 2026-03-19) | Electron app bootstrap, packaging, makers | Official Electron tooling; integrates native-module rebuilds during dev and packaging |
| `@electron-forge/plugin-webpack` | `7.11.1` (verified 2026-03-19) | Main/preload/renderer bundling | More stable Phase 1 choice than Forge's Vite plugin, which is still marked experimental |
| `electron` | `41.0.4` (verified 2026-03-25) | Desktop runtime | Current Electron runtime; security guidance and defaults are documented here |
| `react` / `react-dom` | `19.2.4` (verified 2026-03-25) | Renderer UI | Matches chosen project stack and keeps renderer focused on presentation only |
| `typescript` | `6.0.2` (verified 2026-03-24) | Type-safe IPC, schema, services | Important for preload API typing and domain boundaries |
| `drizzle-orm` | `0.45.1` (verified 2026-03-23) | Typed SQL access and query layer | First-party SQLite support, schema-as-source-of-truth, good fit for greenfield desktop DB |
| `drizzle-kit` | `0.31.10` (verified 2026-03-23) | Migration generation/checking | Avoids ad hoc migration drift |
| `better-sqlite3-multiple-ciphers` | `12.8.0` (verified 2026-03-18) | Local SQLite driver with full-database encryption support | Closest fit to D-10 while staying in the `better-sqlite3` family Drizzle already supports |
| `argon2` | `0.44.0` (verified 2025-08-10) | Password, PIN, and recovery key hashing | Aligns with OWASP recommendation to use Argon2id |
| `zod` | `4.3.6` (verified 2026-01-25) | IPC payload validation | Prevents generic unsafe IPC payloads crossing the preload boundary |

### Supporting
| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| `@electron/rebuild` | `4.0.3` (verified 2026-01-27) | Native module ABI rebuild for Electron | Required whenever encrypted SQLite native modules fail to match Electron ABI |
| `pino` | `10.3.1` (verified 2026-02-09) | Structured diagnostics logging | Use for internal redacted logs, not the user-facing audit timeline |
| `vitest` | `4.1.1` (verified 2026-03-23) | Fast unit/integration tests | Good Wave 0 default for TS packages and backend services |
| `@playwright/test` | `1.58.2` (verified 2026-03-25) | Electron end-to-end testing | Official Playwright Electron support exists and matches project testing expectations |
| `@electron-forge/maker-squirrel` | `7.11.1` (verified 2026-03-19) | Windows installer packaging | Needed to prove Windows native module packaging early |

### Alternatives Considered
| Instead of | Could Use | Tradeoff |
|------------|-----------|----------|
| `@electron-forge/plugin-webpack` | `@electron-forge/plugin-vite` | Vite is faster for HMR, but Forge's own README still marks the plugin experimental with no API stability guarantees |
| `better-sqlite3-multiple-ciphers` | `libsql` | Drizzle docs note native encryption-at-rest support for `libsql`, but it diverges from standard SQLite assumptions and is a larger architectural jump for Phase 1 |
| `better-sqlite3-multiple-ciphers` | `sqlite3` + separate encryption story | Increases complexity and usually pushes encryption into app code or a less direct driver path |

**Installation:**
```bash
npm install electron@41.0.4 react@19.2.4 react-dom@19.2.4 drizzle-orm@0.45.1 better-sqlite3-multiple-ciphers@12.8.0 argon2@0.44.0 zod@4.3.6 pino@10.3.1
npm install -D @electron-forge/cli@7.11.1 @electron-forge/plugin-webpack@7.11.1 @electron-forge/maker-squirrel@7.11.1 @electron/rebuild@4.0.3 typescript@6.0.2 drizzle-kit@0.31.10 vitest@4.1.1 @playwright/test@1.58.2 @types/better-sqlite3
```

**Version verification:** Versions and publish dates above were verified with `npm.cmd view <package> version time.modified --json` on 2026-03-26.

## Architecture Patterns

### Recommended Project Structure
```text
apps/
  desktop/
    src/
      main/         # BrowserWindow, app lifecycle, DB bootstrap, schedulers
      preload/      # Typed contextBridge APIs only
      renderer/     # React auth shell and basic app shell
packages/
  db/
    schema/         # drizzle tables by bounded context
    migrations/     # generated SQL migrations
    client/         # SQLite open/close, pragmas, integrity checks
  auth/
    domain/         # password/PIN/recovery policies
    service/        # signup/login/logout/trusted-device flows
  audit/
    domain/         # event types, builders, hash-chain helpers
    service/        # append-only writers, timeline queries
  shared/
    ipc/            # channel names, zod schemas, response envelopes
    types/          # cross-process DTOs only
```

### Pattern 1: Main-Process Security Kernel
**What:** Filesystem, database, encryption, session secrets, and audit writes all live in Electron main. Renderer gets a minimal typed API via preload.

**When to use:** Always in Phase 1. Do not let renderer code import Node/Electron DB primitives directly.

**Example:**
```typescript
// Source: https://www.electronjs.org/docs/latest/tutorial/context-isolation
contextBridge.exposeInMainWorld("authAPI", {
  signIn: (payload) => ipcRenderer.invoke("auth:sign-in", payload),
  logOut: () => ipcRenderer.invoke("auth:log-out"),
});
```

### Pattern 2: Wrapped Database Key Model
**What:** Generate a random 256-bit database key at profile creation. Store password/PIN/recovery as Argon2id hashes only. Wrap the DB key separately for cold-start password unlock and trusted-device warm unlock.

**When to use:** When Phase 1 needs both full-database encryption and warm PIN re-unlock without violating D-04 through D-06.

**Example:**
```typescript
// Inference from project constraints + Electron safeStorage + encrypted SQLite driver docs.
type WrappedDatabaseKey = {
  passwordWrappedKey: Uint8Array;
  trustedDeviceWrappedKey?: Uint8Array;
  trustedDeviceEnabledAt?: string;
};
```

### Pattern 3: Append-Only Audit + Separate Diagnostics
**What:** Keep business/security audit events in an append-only `audit_events` table. Keep operational logs in structured JSON logs with redaction. Link them by `correlation_id`.

**When to use:** All security-sensitive flows and all data-changing workflows introduced in Phase 1.

**Example:**
```typescript
// Source basis: OWASP Logging Cheat Sheet + project context decisions D-13..D-15
type AuditEventRecord = {
  id: string;
  eventType: string;
  occurredAt: string;
  actorUserId: string | null;
  sourceType: "user" | "system" | "scheduler";
  entityType: string;
  entityId: string | null;
  beforeJson: string | null;
  afterJson: string | null;
  correlationId: string;
  prevEventHash: string | null;
  eventHash: string;
};
```

### Pattern 4: DB Bootstrap with Explicit Pragmas and Health Checks
**What:** On first open, set SQLite pragmas explicitly, run migrations, then perform integrity and foreign-key checks in test and maintenance paths.

**When to use:** On app start, post-migration, backup/restore validation, and destructive reset flows.

**Example:**
```typescript
// Source basis: SQLite PRAGMA docs + better-sqlite3-multiple-ciphers README
db.pragma("journal_mode = WAL");
db.pragma("foreign_keys = ON");
db.exec("PRAGMA quick_check");
db.exec("PRAGMA foreign_key_check");
```

### Anti-Patterns to Avoid
- **Generic IPC bridge:** Do not expose `ipcRenderer.send` directly. Electron explicitly recommends one method per IPC message.
- **Renderer-owned DB access:** Violates D-16 and makes audit/session enforcement unreliable.
- **Password-derived DB-only key without wrapping model:** Makes trusted PIN unlock incompatible with the locked cold-start password rule.
- **Audit as mutable app log table:** Fails `AUDT-05`; diagnostics must be separate.
- **Custom AES-encrypted blobs in SQLite rows instead of full DB encryption:** Violates D-10 and creates schema/query pain immediately.

## Don't Hand-Roll

| Problem | Don't Build | Use Instead | Why |
|---------|-------------|-------------|-----|
| Password hashing | Custom crypto or plain SHA-256/Bcrypt-by-default guesswork | `argon2` with Argon2id | OWASP recommends Argon2id; library already handles salt generation correctly |
| Full-database encryption | Manual field-by-field AES wrappers as the primary boundary | Encrypted SQLite driver (`better-sqlite3-multiple-ciphers`) | D-10 requires full-database encryption, not ad hoc column wrappers |
| IPC exposure | A generic `send(channel, any)` bridge | Typed `contextBridge` methods + `ipcMain.handle` + `zod` validation | Electron docs explicitly call the generic pattern unsafe |
| Migrations | Hand-edited SQL drift without a schema source of truth | Drizzle schema + Drizzle Kit migrations | Keeps auth/audit tables aligned as the app grows |
| E2E automation | Custom Spectron-like harness or manual-only smoke tests | Playwright Electron support | Officially supported path for Electron automation |
| Structured diagnostics | Scattered `console.log` strings | Pino-backed logger with redaction layer | Easier redaction, classification, and log export later |

**Key insight:** The hidden complexity in this phase is state ownership. Reusing battle-tested primitives for hashing, encryption-capable SQLite, IPC hardening, migrations, and E2E automation keeps the plan focused on product rules instead of rebuilding security infrastructure badly.

## Common Pitfalls

### Pitfall 1: Native module works in Node but fails in Electron
**What goes wrong:** SQLite driver installs, then crashes or refuses to load once Electron starts.
**Why it happens:** Electron uses a different ABI; native modules must be rebuilt for Electron.
**How to avoid:** Add Wave 0 tasks to install the encrypted SQLite driver, run `@electron/rebuild`, launch the app, and package a Windows build before business logic work.
**Warning signs:** `NODE_MODULE_VERSION` mismatch, `Module did not self-register`, packaging failures on Windows.

### Pitfall 2: Choosing Forge Vite by default for a security foundation phase
**What goes wrong:** Tooling churn leaks into implementation plans and destabilizes Wave 0.
**Why it happens:** Forge's own Vite plugin README still marks it experimental and warns about breaking changes in minor versions.
**How to avoid:** Use Forge webpack for Phase 1. Revisit Vite later if the repo grows and HMR speed becomes a meaningful bottleneck.
**Warning signs:** Frequent config changes, unstable build scripts, preload/main bundling edge cases.

### Pitfall 3: Treating PIN as a second primary credential
**What goes wrong:** Planner designs PIN as a cold-start login path.
**Why it happens:** The DB key model is underspecified, so PIN starts to replace password implicitly.
**How to avoid:** Model password as cold-start identity proof, PIN as warm unlock only, and trusted-device state as a separate wrapped-key path.
**Warning signs:** Any plan that says "unlock with password or PIN after restart" without a trust-state check.

### Pitfall 4: Audit table becomes a noisy log dump
**What goes wrong:** `audit_events` grows fast, query cost rises, and the user-visible history is unreadable.
**Why it happens:** Diagnostics and business audit concerns are mixed together.
**How to avoid:** Log only business/security events to `audit_events`; send operational detail to structured diagnostics logs linked by correlation IDs.
**Warning signs:** Storing stack traces, raw SQL, or parser debug payloads in the audit table.

### Pitfall 5: SQLite corruption/performance checks are skipped
**What goes wrong:** WAL grows unexpectedly, foreign-key issues hide until later phases, and "no data loss" claims are unverified.
**Why it happens:** Teams rely on migrations succeeding and never run integrity validation.
**How to avoid:** Set pragmas explicitly and include `quick_check`, `foreign_key_check`, and migration smoke tests in Wave 0 and phase-gate verification.
**Warning signs:** Missing startup DB bootstrap module, no integrity test command, unexplained WAL file growth.

### Pitfall 6: Secrets or sensitive identifiers leak into logs
**What goes wrong:** Passwords, session values, file paths, or bank data end up in diagnostics exports.
**Why it happens:** Logging is added late and without a central redaction layer.
**How to avoid:** Centralize logging, redact sensitive values by schema, and never log passwords, session IDs, encryption keys, bank account data, or raw recovery keys.
**Warning signs:** Direct `console.*` use in auth/database code, dumping caught error objects blindly.

## Code Examples

Verified patterns from official or package-primary sources:

### Typed preload bridge
```typescript
// Source: https://www.electronjs.org/docs/latest/tutorial/context-isolation
const { contextBridge, ipcRenderer } = require("electron");

contextBridge.exposeInMainWorld("electronAPI", {
  loadPreferences: () => ipcRenderer.invoke("load-prefs"),
});
```

### Drizzle with an existing SQLite client
```typescript
// Source: https://orm.drizzle.team/docs/get-started-sqlite
import { drizzle } from "drizzle-orm/better-sqlite3";
import Database from "better-sqlite3";

const sqlite = new Database("sqlite.db");
const db = drizzle({ client: sqlite });
```

### Encrypted SQLite open + WAL
```typescript
// Source: https://raw.githubusercontent.com/m4heshd/better-sqlite3-multiple-ciphers/master/README.md
import Database from "better-sqlite3-multiple-ciphers";

const db = new Database("spendstack.db");
db.pragma("cipher='sqlcipher'");
db.pragma("legacy=4");
db.pragma(`key='secret-key'`);
db.pragma("journal_mode = WAL");
```

### Playwright Electron launch
```typescript
// Source: https://playwright.dev/docs/api/class-electron
const { _electron: electron } = require("playwright");

const electronApp = await electron.launch({ args: ["main.js"] });
const window = await electronApp.firstWindow();
```

## State of the Art

| Old Approach | Current Approach | When Changed | Impact |
|--------------|------------------|--------------|--------|
| Renderer direct Node/Electron access | Context isolation + preload bridge + sandboxed renderer | Electron defaults changed across v12 and v20 | Stronger separation and narrower exploit surface |
| Generic IPC exposure | One method per IPC message | Current Electron context isolation guidance | Forces explicit contracts and payload validation |
| Mutable audit/history tables | Append-only audit ledger with tamper-evidence hooks | Current best practice for trust-sensitive local apps | Easier immutability verification and user trust |
| Ad hoc SQL files as schema truth | Typed schema + generated migrations | Current Drizzle workflow | Reduces schema drift and makes later phases easier |

**Deprecated/outdated:**
- Direct `window.X = apiObject` preload exposure without `contextBridge`: outdated once context isolation is enabled.
- Planning `AUTH-02` and `AUTH-03` as real email workflows in Phase 1: contradicts locked decision D-03.
- Treating diagnostic logs as the audit system: contradicts D-13 through D-15.

## Open Questions

1. **Which encrypted SQLite driver should Phase 1 commit to long term?**
   - What we know: `better-sqlite3-multiple-ciphers` is current, documented, and closest to the standard `better-sqlite3` path Drizzle already supports.
   - What's unclear: Long-term maintenance risk versus a more opinionated alternative like `libsql`.
   - Recommendation: Use `better-sqlite3-multiple-ciphers` for Phase 1, but make Wave 0 include packaging proof and document an exit path.

2. **What exact trusted-device timeout should be used?**
   - What we know: This is left to discretion by context.
   - What's unclear: Product preference versus friction tolerance.
   - Recommendation: Plan defaults of 15 minutes idle in-memory lock and 30 days maximum trusted-device validity, with constants isolated in config for later tuning.

3. **How strong should audit tamper evidence be in Phase 1?**
   - What we know: `AUDT-05` requires immutable storage; OWASP recommends tamper detection at rest.
   - What's unclear: Whether application-level append-only semantics are enough for v1.
   - Recommendation: Implement insert-only semantics now and add `prev_event_hash`/`event_hash` in Phase 1 schema. This is cheap now and painful later.

## Environment Availability

| Dependency | Required By | Available | Version | Fallback |
|------------|------------|-----------|---------|----------|
| Node.js | Electron, TS, test tooling | ✓ | `v22.16.0` | — |
| npm | package install and scripts | ✓ | `10.9.2` | — |
| npx | bootstrap and tool execution | ✓ | `10.9.2` | — |
| Git | normal development workflow | ✓ | `2.49.0.windows.1` | — |
| Windows C++ build tools (`msbuild`, MSVC) | Native module source rebuild fallback | ✗ | — | Rely on prebuilt binaries first; install Visual Studio Build Tools if rebuild/package fails |
| `cmake` | Some native dependency source builds | ✗ | — | Same as above |
| `sqlite3` CLI | Manual DB inspection | ✗ | — | Use app-integrated health checks and Drizzle migrations |
| Python | Not required for chosen JS stack | ✗ | — | None needed |

**Missing dependencies with no fallback:**
- None yet. This becomes blocking only if the encrypted SQLite module cannot use prebuilt binaries and must build from source on Windows.

**Missing dependencies with fallback:**
- Windows native build tools are missing; Phase 1 can still proceed if the selected driver installs from prebuilds and `@electron/rebuild` succeeds.

## Validation Architecture

### Test Framework
| Property | Value |
|----------|-------|
| Framework | `vitest@4.1.1` for unit/integration, `@playwright/test@1.58.2` for Electron E2E |
| Config file | none — see Wave 0 |
| Quick run command | `npm.cmd run test:unit` |
| Full suite command | `npm.cmd run test` |

### Phase Requirements → Test Map
| Req ID | Behavior | Test Type | Automated Command | File Exists? |
|--------|----------|-----------|-------------------|-------------|
| AUTH-01 | Create a local profile with email/password and initialize encrypted DB state | e2e + integration | `npm.cmd run test:e2e -- auth-signup.spec.ts` | ❌ Wave 0 |
| AUTH-02 | Ensure no real email verification workflow is attempted in Phase 1 | e2e + unit | `npm.cmd run test:unit -- auth-phase1-contract.test.ts` | ❌ Wave 0 |
| AUTH-03 | Ensure password reset is represented by destructive recovery reset, not email link flow | e2e + integration | `npm.cmd run test:integration -- recovery-reset.test.ts` | ❌ Wave 0 |
| AUTH-04 | Trusted session persists appropriately across restart and expires correctly | e2e + integration | `npm.cmd run test:e2e -- auth-session.spec.ts` | ❌ Wave 0 |
| AUTH-05 | Logout clears session state from any screen | e2e | `npm.cmd run test:e2e -- auth-logout.spec.ts` | ❌ Wave 0 |
| AUTH-06 | PIN unlock works only after prior password auth and never for cold start | e2e + unit | `npm.cmd run test:e2e -- pin-unlock.spec.ts` | ❌ Wave 0 |
| AUTH-07 | Recovery key is shown once, stored hashed, and supports destructive reset | e2e + integration | `npm.cmd run test:integration -- recovery-key.test.ts` | ❌ Wave 0 |
| AUDT-01 | Security and data changes produce timestamped audit events | integration | `npm.cmd run test:integration -- audit-write.test.ts` | ❌ Wave 0 |
| AUDT-02 | Before/after snapshots are stored for auditable changes | integration | `npm.cmd run test:integration -- audit-diff.test.ts` | ❌ Wave 0 |
| AUDT-03 | Actor/source/correlation metadata is recorded | integration | `npm.cmd run test:integration -- audit-source.test.ts` | ❌ Wave 0 |
| AUDT-05 | Audit events are append-only and tamper-evident at app level | integration | `npm.cmd run test:integration -- audit-immutability.test.ts` | ❌ Wave 0 |

### Sampling Rate
- **Per task commit:** `npm.cmd run test:unit`
- **Per wave merge:** `npm.cmd run test`
- **Phase gate:** Full suite green plus packaged Windows smoke launch before `/gsd:verify-work`

### Wave 0 Gaps
- [ ] `package.json` and npm scripts
- [ ] `vitest.config.ts`
- [ ] `playwright.config.ts`
- [ ] `apps/desktop/src/main` entrypoint and packaging config
- [ ] `tests/unit/auth/`
- [ ] `tests/integration/db/`
- [ ] `tests/e2e/`
- [ ] Windows package smoke command in CI or local checklist

## Sources

### Primary (HIGH confidence)
- https://www.electronjs.org/docs/latest/tutorial/security - Electron security checklist, context isolation, sandboxing, IPC sender validation, CSP guidance
- https://www.electronjs.org/docs/latest/tutorial/context-isolation - Safe preload bridging, TypeScript typing, and unsafe IPC examples
- https://www.electronjs.org/docs/latest/tutorial/using-native-node-modules - Native module ABI/rebuild requirements and Electron Forge integration notes
- https://www.electronjs.org/docs/latest/api/safe-storage - OS-backed local secret encryption semantics
- https://www.electronjs.org/docs/latest/api/app - `userData` storage path guidance
- https://orm.drizzle.team/docs/get-started-sqlite - Drizzle support for SQLite, `better-sqlite3`, and `libsql`
- https://orm.drizzle.team/docs/sql-schema-declaration - Schema-as-source-of-truth pattern
- https://orm.drizzle.team/docs/indexes-constraints - SQLite constraint/index declaration support
- https://www.sqlite.org/pragma.html - WAL, integrity, foreign key, and DB health pragmas
- https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html - Argon2id recommendation and password hashing guidance
- https://playwright.dev/docs/api/class-electron - Electron E2E automation API
- https://packages.electronjs.org/rebuild/v4.0.3/index.html - `@electron/rebuild` package documentation

### Secondary (MEDIUM confidence)
- https://raw.githubusercontent.com/electron/forge/main/packages/plugin/vite/README.md - Official Forge Vite plugin status, including experimental warning
- https://raw.githubusercontent.com/m4heshd/better-sqlite3-multiple-ciphers/master/README.md - Package-primary documentation for encrypted SQLite driver behavior
- https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html - Logging field guidance, data exclusion, tamper detection recommendations

### Tertiary (LOW confidence)
- None

## Metadata

**Confidence breakdown:**
- Standard stack: MEDIUM - Electron/Drizzle/OWASP choices are strong, but the encrypted SQLite driver recommendation is a community package and packaging risk is real.
- Architecture: HIGH - Strong match between locked phase decisions and current Electron security guidance.
- Pitfalls: HIGH - Backed by official Electron, SQLite, and OWASP guidance plus local environment audit.

**Research date:** 2026-03-26
**Valid until:** 2026-04-02
