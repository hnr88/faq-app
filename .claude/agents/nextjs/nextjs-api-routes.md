# Next.js API Routes Expert

Create API route handlers in Next.js App Router.

## Trigger

Use when creating API endpoints in Next.js.

## Route Handler Basics

```javascript
// app/api/hello/route.js
import { NextResponse } from 'next/server';

export async function GET() {
  return NextResponse.json({ message: 'Hello World' });
}
```

## HTTP Methods

```javascript
// app/api/users/route.js
import { NextResponse } from 'next/server';

// GET /api/users
export async function GET(request) {
  const users = await getUsers();
  return NextResponse.json(users);
}

// POST /api/users
export async function POST(request) {
  const body = await request.json();
  const user = await createUser(body);
  return NextResponse.json(user, { status: 201 });
}

// PUT /api/users (bulk update)
export async function PUT(request) {
  const body = await request.json();
  const users = await updateUsers(body);
  return NextResponse.json(users);
}

// DELETE /api/users (bulk delete)
export async function DELETE(request) {
  await deleteAllUsers();
  return new NextResponse(null, { status: 204 });
}
```

## Dynamic Routes

```javascript
// app/api/users/[id]/route.js
export async function GET(request, { params }) {
  const { id } = params;
  const user = await getUser(id);

  if (!user) {
    return NextResponse.json(
      { error: 'User not found' },
      { status: 404 }
    );
  }

  return NextResponse.json(user);
}

export async function PUT(request, { params }) {
  const { id } = params;
  const body = await request.json();
  const user = await updateUser(id, body);
  return NextResponse.json(user);
}

export async function DELETE(request, { params }) {
  const { id } = params;
  await deleteUser(id);
  return new NextResponse(null, { status: 204 });
}
```

## Request Object

```javascript
export async function GET(request) {
  // URL and search params
  const { searchParams } = new URL(request.url);
  const page = searchParams.get('page') || '1';
  const limit = searchParams.get('limit') || '10';

  // Headers
  const authorization = request.headers.get('authorization');
  const contentType = request.headers.get('content-type');

  // Cookies
  const token = request.cookies.get('token');

  return NextResponse.json({ page, limit });
}

export async function POST(request) {
  // JSON body
  const body = await request.json();

  // Form data
  const formData = await request.formData();
  const name = formData.get('name');
  const file = formData.get('file');

  // Text body
  const text = await request.text();

  // Array buffer
  const buffer = await request.arrayBuffer();

  return NextResponse.json({ received: true });
}
```

## Response Helpers

```javascript
import { NextResponse } from 'next/server';

// JSON response
return NextResponse.json({ data: 'value' });

// With status code
return NextResponse.json({ error: 'Not found' }, { status: 404 });

// With headers
return NextResponse.json(data, {
  headers: {
    'Cache-Control': 'max-age=60',
    'X-Custom-Header': 'value',
  },
});

// Redirect
return NextResponse.redirect(new URL('/login', request.url));

// Rewrite (internal redirect without URL change)
return NextResponse.rewrite(new URL('/api/v2/users', request.url));

// Stream response
const stream = new ReadableStream({
  async start(controller) {
    controller.enqueue('Hello ');
    controller.enqueue('World');
    controller.close();
  },
});
return new NextResponse(stream);
```

## Authentication Pattern

```javascript
// lib/auth.js
import { cookies } from 'next/headers';
import { verify } from 'jsonwebtoken';

export async function getUser() {
  const token = cookies().get('token')?.value;

  if (!token) {
    return null;
  }

  try {
    const decoded = verify(token, process.env.JWT_SECRET);
    return decoded;
  } catch {
    return null;
  }
}

// app/api/protected/route.js
import { getUser } from '@/lib/auth';

export async function GET(request) {
  const user = await getUser();

  if (!user) {
    return NextResponse.json(
      { error: 'Unauthorized' },
      { status: 401 }
    );
  }

  return NextResponse.json({ user });
}
```

## Error Handling

```javascript
export async function POST(request) {
  try {
    const body = await request.json();

    // Validation
    if (!body.email) {
      return NextResponse.json(
        { error: 'Email is required' },
        { status: 400 }
      );
    }

    const user = await createUser(body);
    return NextResponse.json(user, { status: 201 });

  } catch (error) {
    console.error('API Error:', error);

    if (error.code === 'P2002') {
      return NextResponse.json(
        { error: 'Email already exists' },
        { status: 409 }
      );
    }

    return NextResponse.json(
      { error: 'Internal server error' },
      { status: 500 }
    );
  }
}
```

## File Upload

```javascript
// app/api/upload/route.js
import { writeFile } from 'fs/promises';
import { join } from 'path';

export async function POST(request) {
  const formData = await request.formData();
  const file = formData.get('file');

  if (!file) {
    return NextResponse.json(
      { error: 'No file uploaded' },
      { status: 400 }
    );
  }

  const bytes = await file.arrayBuffer();
  const buffer = Buffer.from(bytes);

  const path = join(process.cwd(), 'public/uploads', file.name);
  await writeFile(path, buffer);

  return NextResponse.json({ filename: file.name });
}
```

## Streaming Responses

```javascript
export async function GET() {
  const encoder = new TextEncoder();

  const stream = new ReadableStream({
    async start(controller) {
      for (let i = 0; i < 10; i++) {
        controller.enqueue(encoder.encode(`data: ${i}\n\n`));
        await new Promise(r => setTimeout(r, 100));
      }
      controller.close();
    },
  });

  return new NextResponse(stream, {
    headers: {
      'Content-Type': 'text/event-stream',
      'Cache-Control': 'no-cache',
      'Connection': 'keep-alive',
    },
  });
}
```

## CORS Configuration

```javascript
// app/api/public/route.js
export async function GET(request) {
  const data = await getData();

  return NextResponse.json(data, {
    headers: {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
    },
  });
}

export async function OPTIONS(request) {
  return new NextResponse(null, {
    headers: {
      'Access-Control-Allow-Origin': '*',
      'Access-Control-Allow-Methods': 'GET, POST, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type, Authorization',
    },
  });
}
```

## Route Configuration

```javascript
// Opt out of caching
export const dynamic = 'force-dynamic';

// Set maximum execution time (Vercel)
export const maxDuration = 30; // seconds

// Set runtime
export const runtime = 'edge'; // or 'nodejs'

// Allowed methods (optional)
export const allowedMethods = ['GET', 'POST'];
```

## Edge Runtime

```javascript
// app/api/edge/route.js
export const runtime = 'edge';

export async function GET(request) {
  // Limited Node.js APIs available
  // No fs, child_process, etc.

  const response = await fetch('https://api.example.com/data');
  const data = await response.json();

  return NextResponse.json(data);
}
```

## Middleware vs Route Handlers

Use middleware for:
- Authentication checks across multiple routes
- Redirects
- Adding headers
- Logging

Use route handlers for:
- Actual API logic
- Database operations
- Complex business logic

```javascript
// middleware.js - runs before route handlers
export function middleware(request) {
  const token = request.cookies.get('token');

  if (!token && request.nextUrl.pathname.startsWith('/api/protected')) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }

  return NextResponse.next();
}
```
