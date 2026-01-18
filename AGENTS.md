# faq-app Agent Reference

Quick reference for AI agents available in the faq-app frontend.

---

## Available Agents

| Agent | Purpose | Location |
|-------|---------|----------|
| **i18n-sync** | Synchronize translation files across locales | `.claude/agents/i18n-sync.md` |
| **nextjs-best-practices** | Verify Next.js patterns compliance | `.claude/agents/nextjs-best-practices.md` |

### Next.js Agents

| Agent | Purpose | Location |
|-------|---------|----------|
| **app-router-expert** | File-based routing guidance | `.claude/agents/nextjs/app-router-expert.md` |
| **nextjs-api-routes** | API route handlers | `.claude/agents/nextjs/nextjs-api-routes.md` |
| **nextjs-compliance-checker** | Enforce App Router patterns | `.claude/agents/nextjs/nextjs-compliance-checker.md` |
| **nextjs-middleware** | Middleware configuration | `.claude/agents/nextjs/nextjs-middleware.md` |
| **server-components-expert** | Server vs Client Components | `.claude/agents/nextjs/server-components-expert.md` |
| **ssr-ssg-strategist** | Rendering strategy guidance | `.claude/agents/nextjs/ssr-ssg-strategist.md` |

### React Agents

| Agent | Purpose | Location |
|-------|---------|----------|
| **react-patterns-expert** | React 19 patterns & best practices | `.claude/agents/react/react-patterns-expert.md` |
| **react-performance** | Performance optimization | `.claude/agents/react/react-performance.md` |
| **react-testing-expert** | Testing with Vitest & Testing Library | `.claude/agents/react/react-testing-expert.md` |
| **tanstack-query-master** | TanStack Query patterns | `.claude/agents/react/tanstack-query-master.md` |
| **zustand-patterns** | Zustand state management | `.claude/agents/react/zustand-patterns.md` |

---

## i18n-sync Agent

**Purpose**: Ensures all translation files are synchronized across all locales.

**Model**: Sonnet

**Triggers**:
- After adding new translation keys
- After modifying existing translations
- After creating components with translations
- Any edit to translation JSON files

**What It Does**:
1. Identifies changes to translation keys
2. Locates all locale files in `src/i18n/messages/`
3. Analyzes each file for missing/extra keys
4. Adds placeholders for missing translations
5. Reports all changes and inconsistencies

**Placeholder Format**:
```json
"newKey": "[TODO: hu] English original text"
```

**Critical Rules**:
- Never deletes translations without confirmation
- Always adds placeholders for missing keys
- Preserves identical key structure across locales
- Validates JSON after modifications

---

## nextjs-best-practices Agent

**Purpose**: Ensures all code follows Next.js optimization patterns.

**Model**: Haiku

**Triggers**:
- After ANY code edit involving JSX or React components

**What It Checks**:
1. **Images**: Using `next/image` instead of `<img>`
2. **Links**: Using `next/link` instead of `<a>` for internal navigation
3. **Scripts**: Using `next/script` instead of `<script>`
4. **Metadata**: Using metadata export instead of `<head>`
5. **Fonts**: Using `next/font` instead of CSS imports

---

## Usage

### Automatic Triggering

Agents should be triggered proactively after relevant edits:

```jsx
// After adding this component with an image
export function Hero() {
  return <Image src="/hero.jpg" alt="Hero" width={800} height={600} />;
}

// nextjs-best-practices will verify correct usage
```

### Manual Triggering

If you need to manually invoke an agent:

> "Please run nextjs-best-practices to check the current file"

---

## Best Practices

1. **Use Next.js built-ins** - Always use next/image, next/link, etc.
2. **Server Components first** - Only use 'use client' when needed
3. **Follow naming conventions** - PascalCase for components, camelCase for hooks
4. **Keep files small** - Under 120 lines
5. **Use @/ imports** - Never relative imports

---

*Last Updated: 2026-01-17*
