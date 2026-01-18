# CLAUDE.md - faq-app

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## CRITICAL RULES - VIOLATION MEANS FAILURE

1. **DO EXACTLY WHAT IS ASKED** - Zero extras, zero nice-to-haves, zero suggestions. If user asks for A, deliver A. NOT A+B.
2. **THINK 3X, DO 1X** - Triple check every line before writing. No exceptions.
3. **NEVER BREAK EXISTING LOGIC** - Preserve all functionality when making changes.
4. **NEVER CHANGE ANYTHING NOT EXPLICITLY REQUESTED** - Fix imports = fix ONLY imports. Fix colors = fix ONLY colors.
5. **WHEN IN DOUBT, ASK** - Better to clarify than break working code. Never assume.
6. **USE NEXT.JS BUILT-IN FEATURES** - ALWAYS use Next.js optimized components and patterns. This is NON-NEGOTIABLE.
7. **USE SHADCN/UI FIRST** - ALWAYS check shadcn components before creating custom UI. Search existing components before creating new ones.

---

## Project Overview

faq-app is a Next.js application with:
- **Next.js 15** with App Router
- **Tailwind CSS v4** for styling
- **shadcn/ui** for UI components (when added)
- **pnpm** as package manager (NEVER use npm or yarn)

---

## Package Manager

**ALWAYS use pnpm** - NEVER use npm or yarn

```bash
# Correct
pnpm install
pnpm add package-name

# WRONG - Never use these
npm install
yarn add
```

---

## Command Restrictions

### NEVER Run These Commands
Tell the user to run these themselves:
- `pnpm dev`, `pnpm build`, `pnpm start`
- Any `npm`, `npx`, `pnpm` commands that start servers

### CAN Run
- Git read commands (git status, git log, git diff)
- Other bash commands (ls, grep, curl, etc.)

---

## Git Rules

- NEVER revert commits
- NEVER run destructive commands (reset --hard, push --force, rebase)
- NEVER amend commits not created by you

---

## shadcn/ui Components (MANDATORY when available)

**NEVER reinvent the wheel. ALWAYS use shadcn/ui components first.**

### Rules
1. **USE shadcn components** - Button, Dialog, Form, Input, etc. are available in `@/components/ui/`
2. **WRAP if needed** - Create wrapper components in modules that extend shadcn components
3. **NEVER recreate** - If shadcn has it, use it. No custom buttons, inputs, modals, etc.
4. **Check first** - Before creating any UI component, check if shadcn has it
5. **CUSTOMIZE WITH PROPS** - Use component props/variants first, NOT custom classNames
6. **SEARCH EXISTING** - Always search codebase for existing components before creating new ones

### Customization Priority (FOLLOW THIS ORDER)
1. **Use existing component** - Search if it already exists in the codebase
2. **Use shadcn variant/prop** - Check if shadcn has a variant for your need
3. **Extend with className** - Only for minor tweaks (spacing, colors from theme)
4. **Create wrapper** - If you need reusable customization, wrap shadcn component
5. **Custom component** - LAST RESORT, only for truly unique UI not covered by shadcn

### BAD vs GOOD Examples
```jsx
// BAD - Custom button when shadcn exists
<button className="px-4 py-2 bg-primary rounded-lg">Click</button>

// GOOD - Use shadcn Button
<Button variant="default">Click</Button>

// BAD - Custom modal
<div className="fixed inset-0 bg-black/50">...</div>

// GOOD - Use shadcn Dialog
<Dialog><DialogContent>...</DialogContent></Dialog>

// BAD - Excessive custom classes on shadcn
<Button className="px-8 py-4 text-lg bg-blue-500 hover:bg-blue-600">

// GOOD - Use variant or minimal customization
<Button variant="default" size="lg">
```

### Import Pattern
```jsx
// Direct shadcn import
import { Button } from '@/components/ui/button';
import { Dialog, DialogContent, DialogTrigger } from '@/components/ui/dialog';

// Wrapped component in module
import { SubmitButton } from '@/modules/forms';
```

---

## Architecture

### File Organization
```
src/
├── app/                    # Next.js App Router pages
│   ├── globals.css        # Global styles
│   ├── layout.js          # Root layout
│   └── page.js            # Home page
├── modules/               # Feature modules (when needed)
│   └── [module-name]/
│       ├── components/    # React components
│       ├── constants/     # Module constants
│       ├── hooks/         # Custom hooks
│       ├── lib/           # Utility functions
│       └── index.js       # Module entry point
├── components/            # Shared UI components
│   └── ui/               # shadcn/ui components
└── lib/                   # Shared utilities
```

### Module Pattern
ALL custom code lives in modules - NO components/hooks outside `/src/modules/`

```
src/modules/[module-name]/
├── components/       # React components
├── constants/        # Module constants
├── hooks/           # Custom hooks
├── lib/             # Utility functions
└── index.js         # Module entry point (exports everything)
```

### Module Creation (MANDATORY)
When creating a new module, ALWAYS create ALL folders with `.gitkeep` files:

```bash
# Required structure for every new module
src/modules/[module-name]/
├── components/.gitkeep
├── constants/.gitkeep
├── hooks/.gitkeep
├── lib/.gitkeep
└── index.js
```

---

## Next.js Patterns

### App Router (MANDATORY)

**Server Components (default):**
```jsx
// src/app/page.js
export default async function Page() {
  const data = await fetchData();
  return <h1>{data.title}</h1>;
}
```

**Client Components:**
```jsx
'use client';

import { useState } from 'react';

export function ClientComponent() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

---

## Import Patterns (MANDATORY)

- **ALWAYS use @/ imports** - Never relative imports like '../'
- **@/ = /src/ directory** - Non-negotiable
- Keep files under 120 lines

```jsx
import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { cn } from '@/lib/utils';
```

**Import Order:**
1. React/external libs
2. Internal modules (@/)
3. Relative imports (only within same module)

---

## Naming Conventions

- **Components**: PascalCase (`UserProfile`)
- **Hooks**: camelCase with "use" prefix (`useUserData`)
- **Constants**: UPPER_SNAKE_CASE (`MAX_RETRIES`)
- **Files**: kebab-case for utilities (`user-utils.js`), PascalCase for components
- **Event handlers**: prefix with "handle" (`handleSubmit`)
- **Booleans**: prefix with "is/has/should" (`isLoading`)

---

## Tailwind CSS

**Use Tailwind for:**
- Spacing: `p-4`, `m-2`, `gap-4`
- Flexbox/Grid: `flex`, `grid`, `items-center`
- Text: `text-lg`, `font-bold`
- Colors: Use CSS variables defined in globals.css
- Responsive: `md:`, `lg:` prefixes

**Avoid:**
- Arbitrary values like `p-[23px]` - use standard scale
- Overly long class strings - extract to components

---

## Next.js Best Practices (MANDATORY)

**ALWAYS use Next.js built-in optimized components:**

### Images - NEVER use `<img>`, ALWAYS use `next/image`
```jsx
// CORRECT
import Image from 'next/image';
<Image src="/hero.jpg" alt="Hero" width={800} height={600} />

// WRONG - Never do this
<img src="/hero.jpg" alt="Hero" />
```

### Links - ALWAYS use `next/link`
```jsx
// CORRECT
import Link from 'next/link';
<Link href="/about">About</Link>

// WRONG - Never do this
<a href="/about">About</a>
```

### Fonts - Use `next/font`
```jsx
// CORRECT - Already configured in layout.js
import { Geist } from 'next/font/google';
```

### Scripts - Use `next/script` for external scripts
```jsx
// CORRECT
import Script from 'next/script';
<Script src="https://example.com/script.js" strategy="lazyOnload" />

// WRONG
<script src="https://example.com/script.js" />
```

### Metadata - Use Next.js metadata API
```jsx
// CORRECT - in page.js or layout.js
export const metadata = {
  title: 'Page Title',
  description: 'Page description',
};
```

### Why This Matters
- **Image**: Automatic optimization, lazy loading, prevents layout shift
- **Link**: Client-side navigation, prefetching, better performance
- **Font**: Zero layout shift, automatic optimization
- **Script**: Control loading strategy, prevent blocking

---

## Agent Usage

Available agents are documented in:
- **Root**: `AGENTS.md` - Overview of all agents
- **Frontend**: `agents.md` - Frontend-specific agents

Use the `/start` command to initialize a session and load all relevant agents.

---

## Execution Standards

- Execute ONLY what is requested
- NO hallucinations
- NO unsolicited improvements
- NO assumptions beyond explicit requirements
- Confirm understanding before implementing complex changes

---

*Last Updated: 2026-01-17*
