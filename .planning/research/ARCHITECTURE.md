# Architecture Research

**Domain:** Personal Finance Desktop Application
**Researched:** March 25, 2026
**Confidence:** HIGH

## Standard Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        UI Layer                             │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │ Import  │  │ Review  │  │ Search  │  │ Dash-   │        │
│  │ UI      │  │ Queue   │  │ UI      │  │ board   │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
│       │            │            │            │              │
├───────┴────────────┴────────────┴────────────┴──────────────┤
│                     Domain Services                          │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Parser Engine                          │    │
│  └─────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Rules Engine                           │    │
│  └─────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Audit System                           │    │
│  └─────────────────────────────────────────────────────┘    │
├─────────────────────────────────────────────────────────────┤
│                     Data Layer                             │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                   │
│  │ Accounts │  │ Trans-   │  │ Audit    │                   │
│  │          │  │ actions  │  │ Events   │                   │
│  └──────────┘  └──────────┘  └──────────┘                   │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Typical Implementation |
|-----------|----------------|------------------------|
| Parser Engine | Extract and normalize bank statements | Bank-specific parsers, normalization pipeline |
| Rules Engine | Apply categorization rules | Priority-based rule evaluation |
| Audit System | Track all data changes | Append-only event log |
| UI Layer | User interaction and display | React components, state management |

## Recommended Project Structure

```
packages/
├── finance-domain/           # Core business logic
│   ├── src/
│   │   ├── entities/         # Domain entities
│   │   ├── services/         # Domain services
│   │   └── repositories/     # Data access
│   └── tests/
├── parser-engine/            # Statement parsing
│   ├── src/
│   │   ├── parsers/          # Bank-specific parsers
│   │   └── normalizers/      # Data normalization
│   └── tests/
├── rules-engine/             # Categorization rules
│   ├── src/
│   │   ├── rules/            # Rule definitions
│   │   └── evaluator/        # Rule processing
│   └── tests/
├── audit-log/                # Audit system
│   ├── src/
│   │   ├── events/           # Event types
│   │   └── logger/           # Event logging
│   └── tests/
├── ui/                       # React components
│   ├── src/
│   │   ├── components/       # UI components
│   │   ├── pages/            # Page components
│   │   └── hooks/            # Custom hooks
│   └── tests/
└── apps/
    └── desktop/              # Electron main process
        ├── src/
        │   ├── main.ts       # Electron entry
        │   └── preload.ts    # IPC bridge
        └── build/
```

### Structure Rationale

- **packages/:** Modular monorepo structure for separation of concerns
- **finance-domain/:** Core business rules isolated from infrastructure
- **apps/desktop/:** Electron-specific code separate from shared packages

## Architectural Patterns

### Pattern 1: Layered Architecture

**What:** Clear separation between UI, domain logic, and data access
**When to use:** Complex business domains like finance
**Trade-offs:** More code organization vs. more files to manage

**Example:**
```typescript
// Domain service doesn't know about UI
class TransactionService {
  categorize(transaction: Transaction, rules: Rule[]): Category {
    // Pure business logic
  }
}
```

### Pattern 2: Domain-Driven Design

**What:** Model based on business concepts, not data structures
**When to use:** Complex domains with rich business rules
**Trade-offs:** Better maintainability vs. learning curve

### Pattern 3: Event Sourcing

**What:** Store state changes as events for audit trail
**When to use:** Financial data requiring strict auditability
**Trade-offs:** Query complexity vs. perfect audit trail

## Data Flow

### Request Flow

```
User Uploads Statement
    ↓
UI → Parser Service → Normalization → Storage
    ↓              ↓           ↓            ↓
Response ← Validation ← Rules ← Database
```

### State Management

```
SQLite Database
    ↓ (queries)
UI Components ←→ Services → Repositories → SQLite Database
```

### Key Data Flows

1. **Import Flow:** File → Parse → Validate → Store → Categorize
2. **Query Flow:** UI → Service → Repository → Database → Results

## Scaling Considerations

| Scale | Architecture Adjustments |
|-------|--------------------------|
| 0-10k transactions | Single SQLite DB, in-memory processing |
| 10k-100k transactions | Indexed queries, background processing |
| 100k+ transactions | Sharding consideration, but unlikely for desktop |

### Scaling Priorities

1. **First bottleneck:** Database queries on large datasets
2. **Second bottleneck:** Parsing large PDF files

## Anti-Patterns

### Anti-Pattern 1: Anemic Domain Model

**What people do:** Put business logic in services instead of entities
**Why it's wrong:** Business rules scattered, hard to maintain
**Do this instead:** Rich domain entities with behavior

### Anti-Pattern 2: Tight Coupling

**What people do:** UI components directly call database
**Why it's wrong:** Changes ripple through system
**Do this instead:** Dependency injection with interfaces

## Integration Points

### External Services

| Service | Integration Pattern | Notes |
|---------|---------------------|-------|
| Bank APIs | None (local-first) | Future consideration |
| AI Services | Optional, anonymized | Consent required |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| UI ↔ Domain | Service interfaces | Dependency injection |
| Domain ↔ Data | Repository pattern | Abstract data access |

## Sources

- Domain-driven design principles
- Electron architecture patterns
- Financial software architecture references

---
*Architecture research for: Personal Finance Desktop Application*
*Researched: March 25, 2026*</content>
<parameter name="filePath">f:\BitBytes\github\spends-studio\.planning\research\ARCHITECTURE.md