# Next.js App Router Expert

Expert guidance on Next.js App Router patterns and file-based routing.

## Trigger

Use when creating Next.js routes, pages, or layouts.

## File-Based Routing

```
app/
├── layout.js           # Root layout (required)
├── page.js            # Home page (/)
├── loading.js         # Loading UI
├── error.js           # Error boundary
├── not-found.js       # 404 page
├── global-error.js    # Root error boundary
│
├── about/
│   └── page.js        # /about
│
├── blog/
│   ├── page.js        # /blog
│   ├── [slug]/
│   │   └── page.js    # /blog/my-post (dynamic)
│   └── [...slug]/
│       └── page.js    # /blog/a/b/c (catch-all)
│
├── (marketing)/       # Route group (no URL segment)
│   ├── layout.js      # Shared layout for group
│   ├── about/
│   └── contact/
│
├── @modal/            # Parallel route
│   └── login/
│       └── page.js
│
└── api/
    └── route.js       # API route (/api)
```

## Special Files

| File | Purpose |
|------|---------|
| `page.js` | UI for route segment |
| `layout.js` | Shared UI wrapping children |
| `loading.js` | Loading UI (Suspense boundary) |
| `error.js` | Error UI (Error boundary) |
| `not-found.js` | 404 UI |
| `route.js` | API endpoint |
| `template.js` | Re-rendered layout on navigation |
| `default.js` | Fallback for parallel routes |

## Page Component

```javascript
// app/blog/page.js
export default function BlogPage() {
  return (
    <main>
      <h1>Blog</h1>
      {/* Page content */}
    </main>
  );
}

// With metadata
export const metadata = {
  title: 'Blog',
  description: 'Read our latest posts',
};

// Dynamic metadata
export async function generateMetadata({ params, searchParams }) {
  const post = await getPost(params.slug);
  return {
    title: post.title,
    description: post.excerpt,
  };
}
```

## Layout Component

```javascript
// app/layout.js (root layout)
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <nav>{/* Navigation */}</nav>
        <main>{children}</main>
        <footer>{/* Footer */}</footer>
      </body>
    </html>
  );
}

// app/dashboard/layout.js (nested layout)
export default function DashboardLayout({ children }) {
  return (
    <div className="flex">
      <aside>{/* Sidebar */}</aside>
      <main>{children}</main>
    </div>
  );
}
```

## Dynamic Routes

### Single Parameter

```javascript
// app/blog/[slug]/page.js
export default function Post({ params }) {
  const { slug } = params;
  return <article>Post: {slug}</article>;
}

// Generate static paths
export async function generateStaticParams() {
  const posts = await getPosts();
  return posts.map((post) => ({
    slug: post.slug,
  }));
}
```

### Multiple Parameters

```javascript
// app/shop/[category]/[product]/page.js
export default function Product({ params }) {
  const { category, product } = params;
  return <div>{category} - {product}</div>;
}
```

### Catch-All Routes

```javascript
// app/docs/[...slug]/page.js
// Matches: /docs/a, /docs/a/b, /docs/a/b/c
export default function Docs({ params }) {
  const { slug } = params; // ['a', 'b', 'c']
  return <div>Path: {slug.join('/')}</div>;
}

// Optional catch-all: [[...slug]]
// Also matches: /docs
```

## Route Groups

Organize routes without affecting URL:

```
app/
├── (marketing)/
│   ├── layout.js      # Marketing layout
│   ├── about/
│   │   └── page.js    # /about
│   └── contact/
│       └── page.js    # /contact
│
├── (shop)/
│   ├── layout.js      # Shop layout
│   ├── products/
│   │   └── page.js    # /products
│   └── cart/
│       └── page.js    # /cart
```

## Parallel Routes

Render multiple pages simultaneously:

```
app/
├── layout.js
├── page.js
├── @dashboard/
│   ├── page.js
│   └── default.js
├── @analytics/
│   ├── page.js
│   └── default.js
```

```javascript
// app/layout.js
export default function Layout({ children, dashboard, analytics }) {
  return (
    <div>
      <main>{children}</main>
      <aside>{dashboard}</aside>
      <aside>{analytics}</aside>
    </div>
  );
}
```

## Intercepting Routes

Show route in modal while preserving context:

```
app/
├── feed/
│   └── page.js           # Feed page
├── photo/
│   └── [id]/
│       └── page.js       # Photo page (direct navigation)
├── @modal/
│   └── (.)photo/
│       └── [id]/
│           └── page.js   # Photo modal (intercepted)
```

Conventions:
- `(.)` - Same level
- `(..)` - One level up
- `(..)(..)` - Two levels up
- `(...)` - From root

## Loading & Error States

```javascript
// app/dashboard/loading.js
export default function Loading() {
  return <div>Loading dashboard...</div>;
}

// app/dashboard/error.js
'use client'; // Error components must be client

export default function Error({ error, reset }) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```

## Navigation

```javascript
import Link from 'next/link';
import { useRouter, usePathname, useSearchParams } from 'next/navigation';

// Link component
<Link href="/about">About</Link>
<Link href="/blog/my-post">Post</Link>
<Link href={{ pathname: '/blog', query: { page: 2 } }}>Page 2</Link>

// Programmatic navigation
function Component() {
  const router = useRouter();

  const navigate = () => {
    router.push('/dashboard');
    router.replace('/login');
    router.back();
    router.forward();
    router.refresh(); // Refresh current route
  };
}

// Get current path
function Component() {
  const pathname = usePathname();
  const searchParams = useSearchParams();
}
```

## Route Handlers (API Routes)

```javascript
// app/api/users/route.js
import { NextResponse } from 'next/server';

export async function GET(request) {
  const users = await getUsers();
  return NextResponse.json(users);
}

export async function POST(request) {
  const body = await request.json();
  const user = await createUser(body);
  return NextResponse.json(user, { status: 201 });
}

// Dynamic route handler
// app/api/users/[id]/route.js
export async function GET(request, { params }) {
  const user = await getUser(params.id);
  if (!user) {
    return NextResponse.json({ error: 'Not found' }, { status: 404 });
  }
  return NextResponse.json(user);
}
```

## Middleware

```javascript
// middleware.js (root level)
import { NextResponse } from 'next/server';

export function middleware(request) {
  // Check auth
  const token = request.cookies.get('token');

  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/:path*'],
};
```

## Best Practices

1. **Colocate related files** - Keep components, tests near pages
2. **Use route groups** - Organize without URL impact
3. **Leverage layouts** - Share UI across routes
4. **Add loading states** - Improve perceived performance
5. **Handle errors** - Add error boundaries at key levels
6. **Generate static paths** - Pre-render dynamic routes when possible
