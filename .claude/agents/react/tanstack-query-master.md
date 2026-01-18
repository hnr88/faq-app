# TanStack Query Master

Advanced TanStack Query patterns for React applications.

## Trigger

Use when implementing complex data fetching, caching, or synchronization.

## Query Key Factories

Centralize and type-safe query keys:

```javascript
// lib/query-keys.js
export const queryKeys = {
  users: {
    all: ['users'],
    lists: () => [...queryKeys.users.all, 'list'],
    list: (filters) => [...queryKeys.users.lists(), { filters }],
    details: () => [...queryKeys.users.all, 'detail'],
    detail: (id) => [...queryKeys.users.details(), id],
  },
  posts: {
    all: ['posts'],
    list: (filters) => [...queryKeys.posts.all, 'list', { filters }],
    detail: (id) => [...queryKeys.posts.all, 'detail', id],
    comments: (postId) => [...queryKeys.posts.all, postId, 'comments'],
  },
};

// Usage
const { data } = useQuery({
  queryKey: queryKeys.users.detail(userId),
  queryFn: () => fetchUser(userId),
});
```

## Advanced Query Patterns

### Dependent Queries

```javascript
function UserPosts({ userId }) {
  // First query
  const { data: user } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetchUser(userId),
  });

  // Dependent query - only runs when user exists
  const { data: posts } = useQuery({
    queryKey: ['posts', user?.id],
    queryFn: () => fetchPostsByUser(user.id),
    enabled: !!user?.id, // Only fetch when user is available
  });

  return <PostList posts={posts} />;
}
```

### Parallel Queries

```javascript
function Dashboard() {
  // Run multiple queries in parallel
  const results = useQueries({
    queries: [
      { queryKey: ['users'], queryFn: fetchUsers },
      { queryKey: ['posts'], queryFn: fetchPosts },
      { queryKey: ['comments'], queryFn: fetchComments },
    ],
  });

  const [users, posts, comments] = results;

  if (results.some(r => r.isLoading)) return <Loading />;

  return <DashboardView users={users.data} posts={posts.data} />;
}

// Dynamic parallel queries
function UsersList({ userIds }) {
  const userQueries = useQueries({
    queries: userIds.map(id => ({
      queryKey: ['user', id],
      queryFn: () => fetchUser(id),
    })),
  });
}
```

### Prefetching

```javascript
function App() {
  const queryClient = useQueryClient();

  // Prefetch on hover
  const handleMouseEnter = (userId) => {
    queryClient.prefetchQuery({
      queryKey: ['user', userId],
      queryFn: () => fetchUser(userId),
      staleTime: 60000, // Consider fresh for 1 minute
    });
  };

  return (
    <Link to={`/user/${id}`} onMouseEnter={() => handleMouseEnter(id)}>
      View Profile
    </Link>
  );
}

// Prefetch in route loader (Next.js/React Router)
async function loader({ params }) {
  await queryClient.prefetchQuery({
    queryKey: ['post', params.id],
    queryFn: () => fetchPost(params.id),
  });
  return null;
}
```

### Initial Data

```javascript
function PostDetail({ postId }) {
  const queryClient = useQueryClient();

  const { data } = useQuery({
    queryKey: ['post', postId],
    queryFn: () => fetchPost(postId),
    // Use cached list data as initial data
    initialData: () => {
      return queryClient
        .getQueryData(['posts'])
        ?.find(post => post.id === postId);
    },
    // When using list data, set a stale time
    initialDataUpdatedAt: () =>
      queryClient.getQueryState(['posts'])?.dataUpdatedAt,
  });
}
```

### Placeholder Data

```javascript
const { data } = useQuery({
  queryKey: ['post', postId],
  queryFn: () => fetchPost(postId),
  // Show immediately while fetching
  placeholderData: {
    id: postId,
    title: 'Loading...',
    content: '',
  },
  // Or use previous data
  placeholderData: keepPreviousData,
});
```

## Mutation Patterns

### Basic Mutation with Invalidation

```javascript
function AddTodo() {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: (newTodo) => axios.post('/todos', newTodo),
    onSuccess: () => {
      // Invalidate and refetch
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });

  return (
    <button onClick={() => mutation.mutate({ title: 'New Todo' })}>
      Add Todo
    </button>
  );
}
```

### Optimistic Updates

```javascript
function TodoItem({ todo }) {
  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: (updatedTodo) => updateTodo(updatedTodo),

    onMutate: async (updatedTodo) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['todos'] });

      // Snapshot previous value
      const previousTodos = queryClient.getQueryData(['todos']);

      // Optimistically update
      queryClient.setQueryData(['todos'], (old) =>
        old.map(t => t.id === updatedTodo.id ? updatedTodo : t)
      );

      // Return context for rollback
      return { previousTodos };
    },

    onError: (err, updatedTodo, context) => {
      // Rollback on error
      queryClient.setQueryData(['todos'], context.previousTodos);
    },

    onSettled: () => {
      // Always refetch after error or success
      queryClient.invalidateQueries({ queryKey: ['todos'] });
    },
  });
}
```

### Mutation with Variables

```javascript
const mutation = useMutation({
  mutationFn: ({ id, ...data }) => updateItem(id, data),
  onSuccess: (data, variables) => {
    // Access variables in callbacks
    console.log('Updated item:', variables.id);
    queryClient.invalidateQueries({ queryKey: ['item', variables.id] });
  },
});

mutation.mutate({ id: 1, name: 'Updated Name' });
```

## Infinite Queries

```javascript
function InfiniteList() {
  const {
    data,
    fetchNextPage,
    hasNextPage,
    isFetchingNextPage,
  } = useInfiniteQuery({
    queryKey: ['posts'],
    queryFn: ({ pageParam = 1 }) => fetchPosts(pageParam),
    getNextPageParam: (lastPage, pages) => {
      if (lastPage.length < 10) return undefined; // No more pages
      return pages.length + 1;
    },
    initialPageParam: 1,
  });

  // Flatten pages
  const posts = data?.pages.flatMap(page => page) ?? [];

  return (
    <div>
      {posts.map(post => <PostCard key={post.id} post={post} />)}

      <button
        onClick={() => fetchNextPage()}
        disabled={!hasNextPage || isFetchingNextPage}
      >
        {isFetchingNextPage ? 'Loading...' : hasNextPage ? 'Load More' : 'No more posts'}
      </button>
    </div>
  );
}
```

## Cache Management

### Manual Cache Updates

```javascript
const queryClient = useQueryClient();

// Get cached data
const cachedUser = queryClient.getQueryData(['user', id]);

// Set cached data
queryClient.setQueryData(['user', id], updatedUser);

// Update cached data
queryClient.setQueryData(['user', id], (old) => ({
  ...old,
  name: 'New Name',
}));

// Remove from cache
queryClient.removeQueries({ queryKey: ['user', id] });

// Invalidate (mark stale, refetch if active)
queryClient.invalidateQueries({ queryKey: ['users'] });

// Invalidate with options
queryClient.invalidateQueries({
  queryKey: ['users'],
  exact: true, // Only exact match
  refetchType: 'active', // Only refetch active queries
});
```

### Cache Persistence

```javascript
import { persistQueryClient } from '@tanstack/react-query-persist-client';
import { createSyncStoragePersister } from '@tanstack/query-sync-storage-persister';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      gcTime: 1000 * 60 * 60 * 24, // 24 hours
    },
  },
});

const persister = createSyncStoragePersister({
  storage: window.localStorage,
});

persistQueryClient({
  queryClient,
  persister,
});
```

## Error Handling

### Global Error Handler

```javascript
const queryClient = new QueryClient({
  queryCache: new QueryCache({
    onError: (error, query) => {
      if (error.status === 401) {
        // Redirect to login
        window.location.href = '/login';
      }
      // Show toast for other errors
      toast.error(`Error: ${error.message}`);
    },
  }),
  mutationCache: new MutationCache({
    onError: (error) => {
      toast.error(`Mutation failed: ${error.message}`);
    },
  }),
});
```

### Per-Query Error Handling

```javascript
const { data, error, isError } = useQuery({
  queryKey: ['user', id],
  queryFn: () => fetchUser(id),
  retry: (failureCount, error) => {
    // Don't retry on 404
    if (error.status === 404) return false;
    // Retry up to 3 times for other errors
    return failureCount < 3;
  },
  retryDelay: (attemptIndex) => Math.min(1000 * 2 ** attemptIndex, 30000),
});

if (isError) {
  return <ErrorMessage error={error} />;
}
```

## Mobile-Specific Configuration

```javascript
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      // Keep data longer on mobile
      staleTime: 1000 * 60 * 5, // 5 minutes
      gcTime: 1000 * 60 * 30, // 30 minutes (was cacheTime)

      // Don't refetch on window focus (mobile doesn't have this)
      refetchOnWindowFocus: false,

      // Refetch when network reconnects
      refetchOnReconnect: true,

      // Retry with backoff
      retry: 2,
      retryDelay: (attemptIndex) =>
        Math.min(1000 * 2 ** attemptIndex, 30000),

      // Return cached data while offline
      networkMode: 'offlineFirst',
    },
  },
});
```

## Best Practices

1. **Use query key factories** - Centralize and organize keys
2. **Invalidate broadly, fetch narrowly** - Invalidate lists, fetch details
3. **Use staleTime** - Reduce unnecessary refetches
4. **Handle errors gracefully** - Show user-friendly messages
5. **Prefetch on hover** - Improve perceived performance
6. **Use optimistic updates** - Instant UI feedback
7. **Keep mutations focused** - One action per mutation
