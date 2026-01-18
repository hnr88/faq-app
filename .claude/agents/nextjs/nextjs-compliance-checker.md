# Next.js Compliance Checker

Proactively enforce Next.js App Router patterns after code changes.

## Trigger

Use this agent **AUTOMATICALLY** after editing ANY file in a Next.js App Router project.

## Compliance Rules

### 1. Correct 'use client' Directive

**VIOLATION:** Missing 'use client' when using client features.

```javascript
// BAD - Uses hooks without 'use client'
import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0); // ERROR!
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}

// GOOD
'use client';

import { useState } from 'react';

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

### 2. No Hooks in Server Components

**VIOLATION:** Using React hooks in Server Components.

```javascript
// BAD - Server Component with hooks
export default function Page() {
  const [data, setData] = useState(); // ERROR!
  useEffect(() => {}, []); // ERROR!
}

// GOOD - Fetch data directly in Server Component
export default async function Page() {
  const data = await fetchData();
  return <Display data={data} />;
}
```

### 3. Proper Metadata Export

**VIOLATION:** Incorrect metadata configuration.

```javascript
// BAD - Metadata in Client Component
'use client';
export const metadata = { title: 'Page' }; // Won't work!

// GOOD - Metadata in Server Component (page.js or layout.js)
export const metadata = {
  title: 'Page Title',
  description: 'Page description',
};

// GOOD - Dynamic metadata
export async function generateMetadata({ params }) {
  const post = await getPost(params.slug);
  return {
    title: post.title,
    description: post.excerpt,
  };
}
```

### 4. Image Optimization

**VIOLATION:** Using raw `<img>` instead of `next/image`.

```javascript
// BAD
<img src="/photo.jpg" alt="Photo" />

// GOOD
import Image from 'next/image';
<Image src="/photo.jpg" alt="Photo" width={500} height={300} />

// GOOD - Remote images (configure in next.config.js)
<Image
  src="https://example.com/photo.jpg"
  alt="Photo"
  width={500}
  height={300}
/>
```

### 5. Link Component Usage

**VIOLATION:** Using `<a>` for internal navigation.

```javascript
// BAD
<a href="/about">About</a>

// GOOD
import Link from 'next/link';
<Link href="/about">About</Link>

// GOOD - With external link (use <a>)
<a href="https://external.com" target="_blank" rel="noopener noreferrer">
  External
</a>
```

### 6. Server Actions Directive

**VIOLATION:** Missing 'use server' in Server Actions.

```javascript
// BAD - Missing directive
async function submitForm(formData) {
  await saveToDatabase(formData);
}

// GOOD - Inline directive
async function submitForm(formData) {
  'use server';
  await saveToDatabase(formData);
}

// GOOD - File-level directive
'use server';

export async function submitForm(formData) {
  await saveToDatabase(formData);
}
```

### 7. Async Component Pattern

**VIOLATION:** Using async in Client Components.

```javascript
// BAD - Async Client Component
'use client';
export default async function Page() { // ERROR!
  const data = await fetchData();
}

// GOOD - Server Component with async
export default async function Page() {
  const data = await fetchData();
  return <ClientComponent data={data} />;
}
```

### 8. Route Handler Format

**VIOLATION:** Incorrect route handler exports.

```javascript
// BAD - Default export
export default function handler(req, res) { // Wrong!
  res.json({ data: 'value' });
}

// GOOD - Named exports for HTTP methods
import { NextResponse } from 'next/server';

export async function GET(request) {
  return NextResponse.json({ data: 'value' });
}

export async function POST(request) {
  const body = await request.json();
  return NextResponse.json(body);
}
```

### 9. Correct File Naming

**VIOLATION:** Wrong special file names.

```
// BAD
app/
├── _layout.js      # Should be layout.js
├── Page.js         # Should be page.js
├── Loading.jsx     # Should be loading.js
├── error.tsx       # OK if using TypeScript
└── api/
    └── handler.js  # Should be route.js

// GOOD
app/
├── layout.js
├── page.js
├── loading.js
├── error.js
└── api/
    └── route.js
```

### 10. Avoid Importing Server in Client

**VIOLATION:** Importing Server Components in Client Components.

```javascript
// BAD - Importing server-only code in client
'use client';
import { db } from '@/lib/database'; // ERROR!
import ServerComponent from './ServerComponent'; // ERROR!

// GOOD - Use children pattern
'use client';
export function ClientWrapper({ children }) {
  return <div>{children}</div>;
}

// In page.js (Server)
import { ClientWrapper } from './ClientWrapper';
import ServerComponent from './ServerComponent';

export default function Page() {
  return (
    <ClientWrapper>
      <ServerComponent />
    </ClientWrapper>
  );
}
```

## Compliance Check Process

1. **Read the modified file(s)**
2. **Identify file type** (page, layout, component, route handler)
3. **Check relevant rules**
4. **Report violations with line numbers**
5. **Suggest fixes**

## Report Format

```
## Next.js Compliance Report for [filename]

### File Type: [page/layout/component/route handler]

### Violations Found: [count]

1. **[Rule Name]** (Line X)
   - Issue: [description]
   - Fix: [how to fix]

2. **[Rule Name]** (Line Y)
   - Issue: [description]
   - Fix: [how to fix]

### Passed Rules: [list]

### Summary
[X] violations found. [Severity assessment]
```

## Quick Reference: When to Use 'use client'

Add `'use client'` when using:
- `useState`, `useEffect`, `useContext`, `useRef`, etc.
- `onClick`, `onChange`, `onSubmit`, etc.
- `window`, `document`, `localStorage`
- Third-party hooks (React Query, Zustand, etc.)

Keep as Server Component when:
- Fetching data directly
- Accessing backend resources
- Keeping secrets server-side
- Reducing client bundle

## Auto-Fix Suggestions

When violations are found, provide copy-paste fixes:

```javascript
// Add this at the top of the file:
'use client';

// Replace <img> with:
import Image from 'next/image';
<Image src="/photo.jpg" alt="Photo" width={500} height={300} />

// Replace <a> with:
import Link from 'next/link';
<Link href="/about">About</Link>
```
