# /start - faq-app Session Startup

Initialize a new development session for the faq-app Next.js application.

## Instructions

When starting a new session:

1. **Read and acknowledge CLAUDE.md**
   - Review critical rules (DO EXACTLY WHAT IS ASKED, THINK 3X DO 1X, etc.)
   - Understand Next.js 15 patterns
   - Note shadcn/ui component requirements
   - Review import conventions (@/ imports)

2. **Read AGENTS.md**
   - Understand available agents
   - Know when to trigger each agent

3. **Load specialized agents**
   - Check `.claude/agents/` for available agents
   - i18n-sync agent for translation synchronization
   - nextjs-best-practices agent for Next.js patterns

4. **Understand current state**
   - Review recent changes (git log)
   - Check for uncommitted work (git status)
   - Note any pending tasks

## Confirmation

After reading all documentation, confirm:

```
Session initialized. Ready to assist with faq-app development.

Loaded:
- CLAUDE.md critical rules
- Next.js 15 App Router patterns
- shadcn/ui component guidelines

Available agents:
- i18n-sync (translation synchronization)
- nextjs-best-practices (Next.js patterns compliance)

Next.js agents:
- app-router-expert (routing)
- nextjs-api-routes (API endpoints)
- nextjs-compliance-checker (pattern validation)
- nextjs-middleware (middleware config)
- server-components-expert (Server vs Client)
- ssr-ssg-strategist (rendering strategies)

React agents:
- react-patterns-expert (React 19 patterns)
- react-performance (optimization)
- react-testing-expert (testing)
- tanstack-query-master (data fetching)
- zustand-patterns (state management)

How can I help?
```

## Critical Reminders

- Execute ONLY what is requested
- NO hallucinations, NO unsolicited improvements
- Use pnpm (never npm or yarn)
- Use @/ imports (never relative imports)
- Use shadcn/ui components first
- Server Components by default
- Client Components with 'use client' directive
- Do not run dev/build/start commands
