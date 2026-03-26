---
phase: 01
slug: core-platform-authentication
status: draft
nyquist_compliant: false
wave_0_complete: false
created: 2026-03-26
---

# Phase 01 - Validation Strategy

> Per-phase validation contract for feedback sampling during execution.

---

## Test Infrastructure

| Property | Value |
|----------|-------|
| **Framework** | `vitest@4.1.1` for unit/integration, `@playwright/test@1.58.2` for Electron E2E |
| **Config file** | `vitest.config.ts` and `playwright.config.ts` (Wave 0 creates both) |
| **Quick run command** | `npm.cmd run test:unit` |
| **Full suite command** | `npm.cmd run test` |
| **Estimated runtime** | ~180 seconds |

---

## Sampling Rate

- **After every task commit:** Run `npm.cmd run test:unit`
- **After every plan wave:** Run `npm.cmd run test`
- **Before `$gsd-verify-work`:** Full suite must be green
- **Max feedback latency:** 180 seconds

---

## Per-Task Verification Map

| Task ID | Plan | Wave | Requirement | Test Type | Automated Command | File Exists | Status |
|---------|------|------|-------------|-----------|-------------------|-------------|--------|
| 01-01-01 | 01 | 0 | AUTH-01, AUTH-04, AUTH-06, AUTH-07, AUDT-01, AUDT-02, AUDT-03, AUDT-05 | smoke + unit | `npm.cmd run test:unit` | ❌ W0 | ⬜ pending |
| 01-02-01 | 02 | 1 | AUTH-01, AUTH-04 | integration + e2e | `npm.cmd run test:e2e -- auth-signup.spec.ts` | ❌ W0 | ⬜ pending |
| 01-03-01 | 03 | 1 | AUTH-05, AUTH-06, AUTH-07 | unit + integration + e2e | `npm.cmd run test:integration -- recovery-key.test.ts` | ❌ W0 | ⬜ pending |
| 01-04-01 | 04 | 2 | AUDT-01, AUDT-02, AUDT-03, AUDT-05 | integration | `npm.cmd run test:integration -- audit-immutability.test.ts` | ❌ W0 | ⬜ pending |
| 01-05-01 | 05 | 2 | AUTH-01, AUTH-04, AUTH-05, AUTH-06, AUTH-07 | e2e | `npm.cmd run test:e2e -- auth-session.spec.ts` | ❌ W0 | ⬜ pending |

*Status: ⬜ pending · ✅ green · ❌ red · ⚠️ flaky*

---

## Wave 0 Requirements

- [ ] `package.json` - scripts for `test`, `test:unit`, `test:integration`, and `test:e2e`
- [ ] `vitest.config.ts` - unit/integration test config
- [ ] `playwright.config.ts` - Electron E2E config
- [ ] `apps/desktop/src/main/` - launchable Electron entrypoint for smoke/E2E
- [ ] `tests/unit/auth/` - auth and crypto test stubs
- [ ] `tests/integration/db/` - DB bootstrap and audit persistence test stubs
- [ ] `tests/e2e/` - signup, session, PIN, logout, and recovery flow specs
- [ ] Windows package smoke command - verifies encrypted SQLite native module rebuild and packaged app launch

---

## Manual-Only Verifications

| Behavior | Requirement | Why Manual | Test Instructions |
|----------|-------------|------------|-------------------|
| One-time recovery key presentation is printable/downloadable and clearly warns about destructive reset | AUTH-07 | UX clarity and print/download affordances are easier to validate visually in Phase 1 | Launch app, create profile, capture recovery setup screen, confirm the key is shown once, printable/downloadable actions are present, and the destructive reset warning is visible |
| Basic app shell is keyboard navigable and visually usable for login/unlock screens | AUTH-01, AUTH-05, AUTH-06 | Accessibility and shell polish need a quick human pass beyond automation | Launch packaged or dev app, tab through signup/login/unlock/logout flows, confirm visible focus, no dead-end keyboard traps, and readable labels |

---

## Validation Sign-Off

- [ ] All tasks have `<automated>` verify or Wave 0 dependencies
- [ ] Sampling continuity: no 3 consecutive tasks without automated verify
- [ ] Wave 0 covers all MISSING references
- [ ] No watch-mode flags
- [ ] Feedback latency < 180s
- [ ] `nyquist_compliant: true` set in frontmatter

**Approval:** pending
