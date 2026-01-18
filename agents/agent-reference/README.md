# Agent Reference

Detailed documentation for AI agents available in faq-app.

## Available Agents

| Agent | Type | Purpose |
|-------|------|---------|
| [i18n-sync](./i18n-sync.md) | Frontend | Translation file synchronization |
| [nextjs-best-practices](./nextjs-best-practices.md) | Frontend | Next.js patterns compliance |

### Next.js Agents

| Agent | Purpose |
|-------|---------|
| app-router-expert | File-based routing guidance |
| nextjs-api-routes | API route handlers |
| nextjs-compliance-checker | Enforce App Router patterns |
| nextjs-middleware | Middleware configuration |
| server-components-expert | Server vs Client Components |
| ssr-ssg-strategist | Rendering strategy guidance |

### React Agents

| Agent | Purpose |
|-------|---------|
| react-patterns-expert | React 19 patterns |
| react-performance | Performance optimization |
| react-testing-expert | Testing with Vitest |
| tanstack-query-master | TanStack Query patterns |
| zustand-patterns | Zustand state management |

## Agent Locations

All agents are defined in `.claude/agents/`:

```
.claude/agents/
├── i18n-sync.md
├── nextjs-best-practices.md
├── nextjs/
│   ├── app-router-expert.md
│   ├── nextjs-api-routes.md
│   ├── nextjs-compliance-checker.md
│   ├── nextjs-middleware.md
│   ├── server-components-expert.md
│   └── ssr-ssg-strategist.md
└── react/
    ├── react-patterns-expert.md
    ├── react-performance.md
    ├── react-testing-expert.md
    ├── tanstack-query-master.md
    └── zustand-patterns.md
```

---

*Last Updated: 2026-01-17*
