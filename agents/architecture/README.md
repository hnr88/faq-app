# Architecture

Technical architecture documentation for faq-app.

## Tech Stack

- **Framework**: Next.js 15 with App Router
- **Language**: JavaScript
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **Package Manager**: pnpm

## Project Structure

```
faq-app/
├── .claude/                    # Claude configuration
│   ├── agents/                # AI agent definitions
│   └── commands/              # Custom commands
├── agents/                     # Documentation hub
├── public/                    # Static assets
├── src/
│   ├── app/                   # Next.js App Router
│   │   ├── globals.css       # Global styles
│   │   ├── layout.js         # Root layout
│   │   └── page.js           # Home page
│   ├── components/            # Shared components
│   │   └── ui/               # shadcn/ui components
│   ├── modules/               # Feature modules
│   │   └── [module-name]/
│   │       ├── components/   # Module components
│   │       ├── hooks/        # Custom hooks
│   │       ├── lib/          # Utilities
│   │       └── index.js      # Module exports
│   └── lib/                   # Shared utilities
├── CLAUDE.md                   # Critical rules
├── AGENTS.md                   # Agent reference
└── agents.md                   # Quick agent reference
```

## Patterns

### Module Pattern

All custom code lives in modules:

```
src/modules/[module-name]/
├── components/       # React components
├── constants/        # Module constants
├── hooks/           # Custom hooks
├── lib/             # Utility functions
└── index.js         # Module entry point
```

### Component Hierarchy

1. **Server Components** (default) - Data fetching, static content
2. **Client Components** ('use client') - Interactivity, state, effects
3. **shadcn/ui** - Base UI components
4. **Module Components** - Feature-specific components

### Import Conventions

- Always use `@/` for imports (never relative `../`)
- Import order: React > External > Internal > Relative

```jsx
import { useState } from 'react';
import { useTranslations } from 'next-intl';
import { Button } from '@/components/ui/button';
import { cn } from '@/lib/utils';
```

---

*Last Updated: 2026-01-17*
