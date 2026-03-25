# Stack Research

**Domain:** Personal Finance Desktop Application
**Researched:** March 25, 2026
**Confidence:** HIGH

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended |
|------------|---------|---------|-----------------|
| Electron | 30.x | Desktop app framework | Standard for cross-platform desktop apps with web technologies, mature ecosystem |
| React | 18.x | Frontend framework | Component-based UI, large ecosystem, TypeScript support |
| TypeScript | 5.x | Type safety | Prevents runtime errors, better IDE support, essential for financial data accuracy |
| SQLite | 3.x | Database | Local-first storage, ACID transactions, encryption support, no server needed |

### Supporting Libraries

| Library | Version | Purpose | When to Use |
|---------|---------|---------|-------------|
| React Router | 6.x | Client-side routing | Multi-page app navigation |
| TanStack Query | 5.x | Data fetching | API calls, caching, background updates |
| Zod | 3.x | Schema validation | Validate financial data structures |
| date-fns | 3.x | Date handling | Parse and format financial dates |
| PDF.js | 4.x | PDF parsing | Extract text from bank statements |
| XLSX | 0.18.x | Excel parsing | Handle CSV/XLSX statement formats |

### Development Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| Vite | Build tool | Fast development server, optimized builds |
| ESLint | Code linting | Catch errors early |
| Playwright | E2E testing | Test user workflows |
| Electron Builder | Packaging | Create installers for Windows/Mac/Linux |

## Installation

```bash
# Core
npm install electron react react-dom typescript sqlite3

# Supporting
npm install @tanstack/react-query zod date-fns pdfjs-dist xlsx react-router-dom

# Dev dependencies
npm install -D vite @vitejs/plugin-react eslint playwright electron-builder
```

## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Electron | Tauri | If Rust backend needed or smaller bundle size priority |
| React | Vue/Svelte | If team prefers different framework |
| SQLite | IndexedDB | If simpler key-value storage sufficient |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| Plain JavaScript | Runtime errors with financial data | TypeScript |
| LocalStorage | No ACID transactions, data loss risk | SQLite |
| External APIs for core features | Privacy concerns, dependency on internet | Local processing |

## Stack Patterns by Variant

**If privacy is paramount:**
- Use SQLCipher for encrypted SQLite
- Because financial data must be protected

**If performance critical:**
- Use Web Workers for parsing
- Because statement processing can be CPU intensive

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| Electron 30.x | React 18.x | Use electron-react-devtools for debugging |
| TypeScript 5.x | React 18.x | Enable strict mode for financial calculations |

## Sources

- Electron official docs — verified current versions
- React ecosystem — standard choices for desktop apps
- SQLite documentation — encryption and performance

---
*Stack research for: Personal Finance Desktop Application*
*Researched: March 25, 2026*</content>
<parameter name="filePath">f:\BitBytes\github\spends-studio\.planning\research\STACK.md