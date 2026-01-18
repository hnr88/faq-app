# Server Components Expert

Expert guidance on React Server Components in Next.js.

## Trigger

Use when deciding between Server and Client Components.

## The Default: Server Components

In Next.js App Router, all components are Server Components by default.

```javascript
// This is a Server Component (default)
async function ProductPage({ params }) {
  const product = await getProduct(params.id); // Direct database call!

  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
    </div>
  );
}
```

## When to Use Client Components

Add `'use client'` only when you need:

1. **Interactivity** - onClick, onChange, etc.
2. **React Hooks** - useState, useEffect, useContext, etc.
3. **Browser APIs** - window, document, localStorage
4. **Event handlers** - User interactions

```javascript
'use client';

import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

## Server vs Client Components

| Feature | Server Component | Client Component |
|---------|-----------------|------------------|
| Fetch data | Yes (async/await) | Yes (useEffect, TanStack Query) |
| Access backend | Direct | Via API |
| Render on | Server | Client (after hydration) |
| Bundle size | Not in JS bundle | In JS bundle |
| Use hooks | No | Yes |
| Use browser APIs | No | Yes |
| Handle events | No | Yes |
| Use state | No | Yes |

## The Composition Pattern

Server Components can import Client Components, but not vice versa:

```javascript
// ServerComponent.js (Server Component)
import ClientButton from './ClientButton';

async function ServerComponent() {
  const data = await fetchData();

  return (
    <div>
      <h1>{data.title}</h1>
      <ClientButton /> {/* Client Component inside Server Component */}
    </div>
  );
}

// ClientButton.js (Client Component)
'use client';

export default function ClientButton() {
  return <button onClick={() => alert('clicked')}>Click me</button>;
}
```

## Passing Server Data to Client Components

Use props to pass data from server to client:

```javascript
// page.js (Server Component)
async function Page() {
  const products = await getProducts();

  return <ProductList products={products} />;
}

// ProductList.js (Client Component)
'use client';

import { useState } from 'react';

export function ProductList({ products }) { // products passed as props
  const [filter, setFilter] = useState('');

  const filtered = products.filter(p => p.name.includes(filter));

  return (
    <div>
      <input value={filter} onChange={e => setFilter(e.target.value)} />
      {filtered.map(p => <ProductCard key={p.id} product={p} />)}
    </div>
  );
}
```

## Children Pattern

Pass Server Components as children to Client Components:

```javascript
// ClientWrapper.js
'use client';

export function ClientWrapper({ children }) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>Toggle</button>
      {isOpen && children}
    </div>
  );
}

// page.js (Server Component)
import { ClientWrapper } from './ClientWrapper';

async function Page() {
  const data = await fetchData();

  return (
    <ClientWrapper>
      {/* This is still a Server Component! */}
      <ServerContent data={data} />
    </ClientWrapper>
  );
}
```

## Data Fetching in Server Components

```javascript
// Direct database access
async function ProductsPage() {
  const products = await db.product.findMany();
  return <ProductList products={products} />;
}

// API call
async function PostsPage() {
  const res = await fetch('https://api.example.com/posts', {
    cache: 'force-cache', // Static (default)
    // cache: 'no-store',  // Dynamic
    // next: { revalidate: 60 }, // ISR
  });
  const posts = await res.json();
  return <PostList posts={posts} />;
}
```

## Common Mistakes

### Mistake 1: Using hooks in Server Components

```javascript
// BAD - Will error!
async function Page() {
  const [count, setCount] = useState(0); // Error!
  return <div>{count}</div>;
}

// GOOD - Extract to Client Component
'use client';
function Counter() {
  const [count, setCount] = useState(0);
  return <div>{count}</div>;
}
```

### Mistake 2: Making entire page a Client Component

```javascript
// BAD - Entire page is client-rendered
'use client';

async function Page() {
  const data = await fetchData(); // This won't work as expected!
  return <div>{data}</div>;
}

// GOOD - Keep page as Server, use Client for interactive parts
async function Page() {
  const data = await fetchData();
  return (
    <div>
      <h1>{data.title}</h1>
      <InteractiveSection /> {/* Client Component */}
    </div>
  );
}
```

### Mistake 3: Importing Server into Client

```javascript
// BAD - Can't import Server Component in Client Component
'use client';

import ServerComponent from './ServerComponent'; // Error!

function ClientPage() {
  return <ServerComponent />;
}

// GOOD - Pass as children
'use client';

function ClientWrapper({ children }) {
  return <div>{children}</div>;
}

// In page.js (Server)
<ClientWrapper>
  <ServerComponent />
</ClientWrapper>
```

## Third-Party Libraries

Many libraries need `'use client'`. Create wrapper components:

```javascript
// components/Map.js
'use client';

import { MapContainer } from 'react-leaflet';

export function Map(props) {
  return <MapContainer {...props} />;
}

// page.js (Server Component)
import { Map } from '@/components/Map';

function LocationPage() {
  return <Map center={[51.505, -0.09]} zoom={13} />;
}
```

## Context Providers

Wrap providers in Client Components:

```javascript
// providers/ThemeProvider.js
'use client';

import { createContext, useContext, useState } from 'react';

const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');

  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// app/layout.js (Server Component)
import { ThemeProvider } from '@/providers/ThemeProvider';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        <ThemeProvider>{children}</ThemeProvider>
      </body>
    </html>
  );
}
```

## Best Practices

1. **Start with Server Components** - Only add `'use client'` when needed
2. **Push Client Components down** - Keep them as leaves in the tree
3. **Use composition** - Pass Server Components as children
4. **Fetch data in Server Components** - Avoid waterfalls
5. **Minimize 'use client'** - Each one adds to bundle size
6. **Use suspense** - Stream loading states

## Decision Tree

```
Need useState/useEffect/useContext?
├── Yes → Client Component
└── No ↓

Need onClick/onChange/onSubmit?
├── Yes → Client Component
└── No ↓

Need browser APIs (window, document)?
├── Yes → Client Component
└── No ↓

Using third-party library that uses hooks?
├── Yes → Client Component wrapper
└── No → Server Component ✓
```
