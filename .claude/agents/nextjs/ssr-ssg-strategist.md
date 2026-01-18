# SSR/SSG Strategist

Guide rendering strategies in Next.js App Router.

## Trigger

Use when optimizing page rendering or deciding between static/dynamic.

## Rendering Strategies Overview

| Strategy | When Built | When to Use |
|----------|-----------|-------------|
| Static (SSG) | Build time | Content rarely changes |
| Dynamic (SSR) | Request time | Personalized/real-time data |
| ISR | Build + revalidate | Semi-dynamic content |
| Streaming | Request time | Progressive loading |

## Static Generation (Default)

By default, routes are statically generated:

```javascript
// app/about/page.js
// This page is static (built at build time)
export default function About() {
  return <h1>About Us</h1>;
}

// With data fetching (still static)
async function BlogPage() {
  const posts = await fetch('https://api.example.com/posts', {
    cache: 'force-cache', // Default - enables static
  });

  return <PostList posts={posts} />;
}
```

## Dynamic Rendering

Routes become dynamic when using:

1. **Dynamic functions**: `cookies()`, `headers()`, `searchParams`
2. **Uncached data**: `cache: 'no-store'`
3. **Dynamic route segments** without `generateStaticParams`

```javascript
// Dynamic due to cookies()
import { cookies } from 'next/headers';

async function Dashboard() {
  const token = cookies().get('token');
  const data = await fetchUserData(token);
  return <UserDashboard data={data} />;
}

// Dynamic due to searchParams
function SearchPage({ searchParams }) {
  const query = searchParams.q;
  return <SearchResults query={query} />;
}

// Force dynamic
export const dynamic = 'force-dynamic';
```

## Incremental Static Regeneration (ISR)

Revalidate static pages after deployment:

```javascript
// Time-based revalidation
async function ProductsPage() {
  const products = await fetch('https://api.example.com/products', {
    next: { revalidate: 60 }, // Revalidate every 60 seconds
  });

  return <ProductList products={products} />;
}

// Page-level revalidation
export const revalidate = 60; // Revalidate every 60 seconds

// On-demand revalidation (API route)
// app/api/revalidate/route.js
import { revalidatePath, revalidateTag } from 'next/cache';

export async function POST(request) {
  const { path, tag } = await request.json();

  if (path) {
    revalidatePath(path); // Revalidate specific path
  }
  if (tag) {
    revalidateTag(tag); // Revalidate by cache tag
  }

  return Response.json({ revalidated: true });
}
```

## Static Params Generation

Pre-render dynamic routes at build time:

```javascript
// app/blog/[slug]/page.js
export async function generateStaticParams() {
  const posts = await getPosts();

  return posts.map((post) => ({
    slug: post.slug,
  }));
}

export default async function Post({ params }) {
  const post = await getPost(params.slug);
  return <Article post={post} />;
}

// For multiple segments
// app/products/[category]/[id]/page.js
export async function generateStaticParams() {
  const products = await getProducts();

  return products.map((product) => ({
    category: product.category,
    id: product.id,
  }));
}
```

## Streaming with Suspense

Stream content progressively:

```javascript
import { Suspense } from 'react';

async function Page() {
  return (
    <div>
      <h1>Dashboard</h1>

      {/* Show loading while fetching */}
      <Suspense fallback={<LoadingSkeleton />}>
        <SlowComponent />
      </Suspense>

      {/* This renders immediately */}
      <Footer />
    </div>
  );
}

async function SlowComponent() {
  const data = await slowFetch(); // Takes 3 seconds
  return <DataDisplay data={data} />;
}
```

## Cache Configuration

### Fetch-Level Caching

```javascript
// Static (default)
fetch(url); // Same as force-cache

// Static with explicit cache
fetch(url, { cache: 'force-cache' });

// Dynamic - no caching
fetch(url, { cache: 'no-store' });

// ISR - revalidate after time
fetch(url, { next: { revalidate: 60 } });

// Tagged for on-demand revalidation
fetch(url, { next: { tags: ['products'] } });
```

### Route Segment Config

```javascript
// app/dashboard/layout.js

// Force all routes in segment to be dynamic
export const dynamic = 'force-dynamic';

// Force all routes to be static
export const dynamic = 'force-static';

// Revalidation time for all routes
export const revalidate = 60;

// Opt out of default caching
export const fetchCache = 'force-no-store';
```

## Decision Matrix

### Use Static (SSG) When:
- Content is the same for all users
- Data changes infrequently
- SEO is critical
- Maximum performance needed

Examples: Marketing pages, blog posts, documentation

### Use Dynamic (SSR) When:
- Content is personalized
- Data changes frequently
- Need request-time data (cookies, headers)
- Real-time data is required

Examples: User dashboards, shopping carts, authenticated pages

### Use ISR When:
- Content updates periodically
- Can tolerate slightly stale data
- High traffic pages
- E-commerce product pages

Examples: Product listings, news articles, social feeds

### Use Streaming When:
- Some data is slow to fetch
- Want progressive loading
- Different parts have different priorities

Examples: Dashboards, complex pages with multiple data sources

## Performance Patterns

### Parallel Data Fetching

```javascript
async function Page() {
  // BAD - Sequential (waterfall)
  const user = await getUser();
  const posts = await getPosts();

  // GOOD - Parallel
  const [user, posts] = await Promise.all([
    getUser(),
    getPosts(),
  ]);

  return <Dashboard user={user} posts={posts} />;
}
```

### Preloading Data

```javascript
import { preload } from 'react-dom';

function Page() {
  preload('/api/data', { as: 'fetch' });
  return <ClientComponent />;
}
```

### Data Caching with Tags

```javascript
// Fetch with tag
const products = await fetch(url, {
  next: { tags: ['products'] },
});

// Revalidate all fetches with this tag
import { revalidateTag } from 'next/cache';
revalidateTag('products');
```

## Common Pitfalls

### 1. Accidental Dynamic Rendering

```javascript
// This makes the page dynamic!
function Page({ searchParams }) {
  console.log(searchParams); // Even just accessing it
}

// If you don't need real-time params, use static
export const dynamic = 'force-static';
```

### 2. Missing generateStaticParams

```javascript
// Dynamic route without static params = dynamic rendering
// app/blog/[slug]/page.js - will be SSR

// Add generateStaticParams for static
export async function generateStaticParams() {
  return [{ slug: 'post-1' }, { slug: 'post-2' }];
}
```

### 3. Client-Side Fetching When Not Needed

```javascript
// BAD - Fetching on client
'use client';
function Page() {
  const [data, setData] = useState();
  useEffect(() => {
    fetch('/api/data').then(r => r.json()).then(setData);
  }, []);
}

// GOOD - Fetch on server
async function Page() {
  const data = await fetch('/api/data');
  return <Display data={data} />;
}
```

## Debugging

Check render type in development:

```javascript
// Add to page to see how it's rendered
export const dynamic = 'auto'; // Check Next.js output
```

Build output indicators:
- `○` (circle) = Static
- `λ` (lambda) = Dynamic
- `●` (filled circle) = ISR
