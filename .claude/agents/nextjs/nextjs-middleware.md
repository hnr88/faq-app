# Next.js Middleware Expert

Create and configure Next.js middleware for authentication, redirects, and request handling.

## Trigger

Use when implementing authentication, redirects, headers, or request interception.

## Basic Middleware

```javascript
// middleware.js (root level, next to app/)
import { NextResponse } from 'next/server';

export function middleware(request) {
  // Log all requests
  console.log(`${request.method} ${request.nextUrl.pathname}`);

  return NextResponse.next();
}
```

## Matcher Configuration

```javascript
export const config = {
  // Match specific paths
  matcher: [
    '/dashboard/:path*',
    '/api/:path*',
    '/admin/:path*',
  ],
};

// Or use a function for complex matching
export const config = {
  matcher: [
    /*
     * Match all paths except:
     * - _next (Next.js internals)
     * - static files (images, fonts, etc.)
     */
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)',
  ],
};
```

## Authentication Middleware

```javascript
import { NextResponse } from 'next/server';

export function middleware(request) {
  const token = request.cookies.get('auth-token')?.value;
  const { pathname } = request.nextUrl;

  // Public paths that don't require auth
  const publicPaths = ['/login', '/register', '/forgot-password', '/'];

  // Check if path is public
  const isPublicPath = publicPaths.some(path =>
    pathname === path || pathname.startsWith('/api/public')
  );

  // Redirect to login if not authenticated
  if (!token && !isPublicPath) {
    const loginUrl = new URL('/login', request.url);
    loginUrl.searchParams.set('redirect', pathname);
    return NextResponse.redirect(loginUrl);
  }

  // Redirect to dashboard if already authenticated
  if (token && (pathname === '/login' || pathname === '/register')) {
    return NextResponse.redirect(new URL('/dashboard', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!_next/static|_next/image|favicon.ico).*)'],
};
```

## Role-Based Access

```javascript
import { NextResponse } from 'next/server';
import { jwtVerify } from 'jose';

const secret = new TextEncoder().encode(process.env.JWT_SECRET);

export async function middleware(request) {
  const token = request.cookies.get('token')?.value;
  const { pathname } = request.nextUrl;

  // Admin routes require admin role
  if (pathname.startsWith('/admin')) {
    if (!token) {
      return NextResponse.redirect(new URL('/login', request.url));
    }

    try {
      const { payload } = await jwtVerify(token, secret);

      if (payload.role !== 'admin') {
        return NextResponse.redirect(new URL('/dashboard', request.url));
      }
    } catch {
      return NextResponse.redirect(new URL('/login', request.url));
    }
  }

  return NextResponse.next();
}
```

## Redirect Patterns

```javascript
import { NextResponse } from 'next/server';

export function middleware(request) {
  const { pathname } = request.nextUrl;

  // Permanent redirect (301)
  if (pathname === '/old-page') {
    return NextResponse.redirect(new URL('/new-page', request.url), {
      status: 301,
    });
  }

  // Temporary redirect (307)
  if (pathname === '/maintenance') {
    return NextResponse.redirect(new URL('/coming-soon', request.url));
  }

  // Redirect with preserved query params
  if (pathname === '/search') {
    const url = request.nextUrl.clone();
    url.pathname = '/products';
    // searchParams are preserved automatically
    return NextResponse.redirect(url);
  }

  return NextResponse.next();
}
```

## Rewrite (Internal Redirect)

```javascript
export function middleware(request) {
  const { pathname } = request.nextUrl;

  // A/B testing - rewrite without changing URL
  if (pathname === '/landing') {
    const variant = Math.random() > 0.5 ? 'a' : 'b';
    return NextResponse.rewrite(new URL(`/landing-${variant}`, request.url));
  }

  // API versioning
  if (pathname.startsWith('/api/') && !pathname.includes('/v')) {
    const newPath = pathname.replace('/api/', '/api/v2/');
    return NextResponse.rewrite(new URL(newPath, request.url));
  }

  return NextResponse.next();
}
```

## Adding Headers

```javascript
export function middleware(request) {
  // Clone the response
  const response = NextResponse.next();

  // Add security headers
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('X-XSS-Protection', '1; mode=block');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');

  // Add custom headers
  response.headers.set('X-Custom-Header', 'my-value');

  // Pass user info to pages via headers
  const token = request.cookies.get('token')?.value;
  if (token) {
    response.headers.set('X-User-Token', token);
  }

  return response;
}
```

## Geolocation-Based Content

```javascript
export function middleware(request) {
  // Geolocation available on Vercel Edge
  const country = request.geo?.country || 'US';
  const city = request.geo?.city || 'Unknown';

  // Redirect based on country
  if (country === 'GB' && !request.nextUrl.pathname.startsWith('/uk')) {
    return NextResponse.redirect(new URL('/uk' + request.nextUrl.pathname, request.url));
  }

  // Pass geo info to pages
  const response = NextResponse.next();
  response.headers.set('X-Country', country);
  response.headers.set('X-City', city);

  return response;
}
```

## Rate Limiting (Basic)

```javascript
import { NextResponse } from 'next/server';

const rateLimitMap = new Map();

export function middleware(request) {
  const ip = request.ip ?? '127.0.0.1';
  const now = Date.now();
  const windowMs = 60 * 1000; // 1 minute window
  const limit = 100; // requests per window

  const requestLog = rateLimitMap.get(ip) || [];

  // Filter requests within window
  const recentRequests = requestLog.filter(time => now - time < windowMs);

  if (recentRequests.length >= limit) {
    return NextResponse.json(
      { error: 'Too many requests' },
      { status: 429 }
    );
  }

  recentRequests.push(now);
  rateLimitMap.set(ip, recentRequests);

  return NextResponse.next();
}
```

## Logging Middleware

```javascript
export function middleware(request) {
  const start = Date.now();

  // Get response
  const response = NextResponse.next();

  // Log after response
  const duration = Date.now() - start;
  console.log({
    method: request.method,
    path: request.nextUrl.pathname,
    status: response.status,
    duration: `${duration}ms`,
    ip: request.ip,
    userAgent: request.headers.get('user-agent'),
  });

  return response;
}
```

## Cookies in Middleware

```javascript
export function middleware(request) {
  // Read cookies
  const theme = request.cookies.get('theme')?.value;
  const token = request.cookies.get('token');

  // Set cookies on response
  const response = NextResponse.next();

  // Set a cookie
  response.cookies.set('visited', 'true', {
    httpOnly: true,
    secure: process.env.NODE_ENV === 'production',
    sameSite: 'lax',
    maxAge: 60 * 60 * 24, // 1 day
  });

  // Delete a cookie
  response.cookies.delete('old-cookie');

  return response;
}
```

## Edge Runtime Limitations

Middleware runs on Edge Runtime with limitations:

**Available:**
- `fetch`
- Web Crypto API
- `TextEncoder/TextDecoder`
- `URL`
- `Headers`, `Request`, `Response`

**Not Available:**
- Node.js APIs (`fs`, `path`, `crypto` from node)
- Database connections (use API routes instead)
- Large npm packages

```javascript
// Use jose instead of jsonwebtoken (edge-compatible)
import { jwtVerify } from 'jose';

// Use edge-compatible database clients
import { createClient } from '@libsql/client/web';
```

## Best Practices

1. **Keep middleware lightweight** - Heavy computation slows all requests
2. **Use matcher** - Only run on necessary paths
3. **Handle errors** - Don't let middleware crash
4. **Use Edge-compatible libraries** - Check package compatibility
5. **Cache authentication** - Don't verify JWT on every static request
