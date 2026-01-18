# Architecture Decision Records (ADRs)

This directory contains Architecture Decision Records for the faq-app project.

## ADR Index

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| ADR-001 | Next.js 15 for Frontend | Accepted | 2026-01-17 |
| ADR-002 | pnpm Package Manager | Accepted | 2026-01-17 |
| ADR-003 | Tailwind CSS v4 for Styling | Accepted | 2026-01-17 |
| ADR-004 | shadcn/ui Components | Accepted | 2026-01-17 |

---

## ADR Template

```markdown
## ADR-XXX: [Decision Title]

- **Status**: [Proposed/Accepted/Deprecated/Superseded]
- **Date**: [YYYY-MM-DD]
- **Context**: Background information and problem statement
- **Decision**: What was decided
- **Consequences**: Results of the decision (positive and negative)
- **Alternatives**: Other options considered
```

---

## Status Definitions

| Status | Description |
|--------|-------------|
| **Proposed** | Under discussion |
| **Accepted** | Approved and in use |
| **Deprecated** | No longer recommended |
| **Superseded** | Replaced by a newer decision |

---

## Accepted Decisions

### ADR-001: Next.js 15 for Frontend

- **Status**: Accepted
- **Date**: 2026-01-17
- **Context**: Need modern React framework with SSR support
- **Decision**: Use Next.js 15 with App Router
- **Consequences**:
  - Positive: Server components, modern patterns, excellent DX
  - Negative: Learning curve for App Router
- **Alternatives**: Remix, Vite + React

### ADR-002: pnpm Package Manager

- **Status**: Accepted
- **Date**: 2026-01-17
- **Context**: Need efficient package manager
- **Decision**: Use pnpm exclusively (never npm or yarn)
- **Consequences**:
  - Positive: Fast, efficient disk usage, workspace support
  - Negative: Team must learn pnpm
- **Alternatives**: npm, yarn

### ADR-003: Tailwind CSS v4 for Styling

- **Status**: Accepted
- **Date**: 2026-01-17
- **Context**: Need utility-first CSS framework
- **Decision**: Use Tailwind CSS v4
- **Consequences**:
  - Positive: Fast styling, consistent design system
  - Negative: HTML can be verbose with classes
- **Alternatives**: CSS Modules, styled-components

### ADR-004: shadcn/ui Components

- **Status**: Accepted
- **Date**: 2026-01-17
- **Context**: Need accessible, customizable UI components
- **Decision**: Use shadcn/ui with Radix primitives
- **Consequences**:
  - Positive: Full control, accessible, well-designed
  - Negative: Must maintain components in project
- **Alternatives**: Material UI, Chakra UI, Ant Design

---

## Adding New ADRs

1. Use the next available number (ADR-XXX)
2. Follow the template above
3. Update the ADR Index table
4. Get team review before marking as Accepted
