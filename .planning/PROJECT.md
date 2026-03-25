# SpendStack

## What This Is

SpendStack is a local-first personal and family finance desktop application that helps users understand their finances by analyzing bank statements and turning them into clear insights about spending, income, and financial trends. The product prioritizes accuracy of financial data, strong privacy guarantees, local-first architecture, transparent financial insights, and extensibility for future cloud sync and mobile apps. The long-term goal is to provide a trusted personal finance organizer for individuals and families.

## Core Value

Accuracy of financial data and strong privacy guarantees — sensitive financial data never leaves the user's device unless explicitly allowed.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] Statement Import: Users can upload bank statements in PDF, CSV, XLSX formats for ICICI Bank, Bank of Baroda, Kotak Bank (Savings and Current accounts)
- [ ] Parsing & Normalization: Process statements through upload, extraction, parsing, normalization, duplicate detection, transfer detection, categorization, review queue, finalization
- [ ] Duplicate Detection: Detect and handle duplicate transactions with user override option
- [ ] Review Queue: Human review required for low-confidence parsing transactions
- [ ] Categorization: Priority rule engine (manual override, user rule, transfer detection, built-in rules, AI suggestion, uncategorized fallback)
- [ ] Transfer Detection: Auto-detect and exclude transfers between own accounts from spending analytics
- [ ] Family Workspace: Multiple user profiles with shared family workspace, relationship privacy, selective account sharing
- [ ] Spend Analytics: Category spending breakdown, recurring expense detection, unusual spend alerts, monthly cash flow, savings rate estimates
- [ ] Global Search: Search across transactions, merchants, categories, audit history, accounts
- [ ] Audit Trail: Strict audit system with timestamp, action, previous/new values, source; viewable audit history
- [ ] AI Insights: Optional AI insights with user consent, only on anonymized/aggregated data
- [ ] Authentication: Email + password login, optional PIN unlock, recovery key system
- [ ] Security: Sensitive DB fields encrypted, statement retention with auto-delete after 7 days

### Out of Scope

- Credit card statements — deferred to future version
- Cloud sync — planned for v1.5
- Mobile apps — future
- Web app — future
- Bank integrations/open banking — later if desired
- Biometrics (Windows Hello/Touch ID) — future
- Budgeting — v1.1
- Export support — v1.1
- Localization — v1.2

## Context

This is a greenfield project building a desktop personal finance app. Target users include individual users, power users managing multiple accounts, and family households. The app must work offline (local-first), prioritize privacy, and be extensible for future features. Chosen stack: Electron desktop framework, React + TypeScript frontend, npm package manager, SQLite database, monorepo structure.

## Constraints

- **Tech Stack**: Electron + React + TypeScript + SQLite — chosen for desktop app with local-first architecture
- **Privacy**: Local-first, no data leaves device without explicit consent
- **Performance**: Single statement import target up to 10,000 rows
- **Accessibility**: Must support keyboard navigation, contrast-safe UI, screen reader labels
- **Timeline**: v1 includes core import and analytics features
- **Security**: Sensitive fields encrypted, structured logging with redaction

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Electron + React + TypeScript stack | Desktop app with modern web tech, local-first capabilities | — Pending |
| SQLite database | Local storage, encryption support, no server required | — Pending |
| Monorepo structure | Modular packages for domain, parser, rules, audit, UI | — Pending |
| Local authentication only | Privacy-first, no cloud accounts initially | — Pending |
| Feature flags from day one | Safe rollout of AI insights, experimental parsers | — Pending |

---
*Last updated: [current date] after initialization*</content>
<parameter name="filePath">f:\BitBytes\github\spends-studio\.planning\PROJECT.md