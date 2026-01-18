# Zustand Patterns

Advanced Zustand state management patterns.

## Trigger

Use when implementing complex state management with Zustand.

## Store Architecture

### Basic Store

```javascript
import { create } from 'zustand';

const useStore = create((set, get) => ({
  // State
  count: 0,

  // Actions
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),

  // Async actions
  fetchAndSet: async () => {
    const response = await fetch('/api/count');
    const data = await response.json();
    set({ count: data.count });
  },

  // Access current state
  double: () => get().count * 2,
}));
```

### Slices Pattern (Large Stores)

```javascript
// slices/userSlice.js
export const createUserSlice = (set, get) => ({
  user: null,
  isAuthenticated: false,

  setUser: (user) => set({ user, isAuthenticated: !!user }),
  logout: () => set({ user: null, isAuthenticated: false }),
});

// slices/cartSlice.js
export const createCartSlice = (set, get) => ({
  items: [],

  addItem: (item) => set((state) => ({
    items: [...state.items, item],
  })),

  removeItem: (id) => set((state) => ({
    items: state.items.filter((item) => item.id !== id),
  })),

  getTotal: () => {
    const { items } = get();
    return items.reduce((sum, item) => sum + item.price, 0);
  },
});

// store/index.js
import { create } from 'zustand';
import { createUserSlice } from './slices/userSlice';
import { createCartSlice } from './slices/cartSlice';

export const useStore = create((...args) => ({
  ...createUserSlice(...args),
  ...createCartSlice(...args),
}));
```

### Separate Stores (Feature-Based)

```javascript
// stores/useAuthStore.js
export const useAuthStore = create((set) => ({
  user: null,
  token: null,
  setAuth: ({ user, token }) => set({ user, token }),
  clearAuth: () => set({ user: null, token: null }),
}));

// stores/useCartStore.js
export const useCartStore = create((set) => ({
  items: [],
  addItem: (item) => set((s) => ({ items: [...s.items, item] })),
}));

// Usage in components
function Header() {
  const user = useAuthStore((s) => s.user);
  const cartItems = useCartStore((s) => s.items);
}
```

## Middleware

### Persist Middleware

```javascript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';

const useStore = create(
  persist(
    (set, get) => ({
      theme: 'dark',
      language: 'en',

      setTheme: (theme) => set({ theme }),
      setLanguage: (language) => set({ language }),
    }),
    {
      name: 'app-settings', // localStorage key
      storage: createJSONStorage(() => localStorage),

      // Only persist specific fields
      partialize: (state) => ({
        theme: state.theme,
        language: state.language,
      }),

      // Handle version migrations
      version: 1,
      migrate: (persistedState, version) => {
        if (version === 0) {
          // Migrate from version 0 to 1
          persistedState.language = persistedState.lang || 'en';
          delete persistedState.lang;
        }
        return persistedState;
      },
    }
  )
);
```

### Immer Middleware

```javascript
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

const useStore = create(
  immer((set) => ({
    users: [],
    posts: {},

    // Mutate directly with immer
    addUser: (user) => set((state) => {
      state.users.push(user);
    }),

    updatePost: (id, data) => set((state) => {
      state.posts[id] = { ...state.posts[id], ...data };
    }),

    deleteUser: (id) => set((state) => {
      const index = state.users.findIndex((u) => u.id === id);
      if (index !== -1) {
        state.users.splice(index, 1);
      }
    }),
  }))
);
```

### DevTools Middleware

```javascript
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

const useStore = create(
  devtools(
    (set) => ({
      count: 0,
      increment: () => set(
        (state) => ({ count: state.count + 1 }),
        false,
        'increment' // Action name for devtools
      ),
    }),
    { name: 'CounterStore' } // Store name in devtools
  )
);
```

### Combined Middleware

```javascript
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';
import { immer } from 'zustand/middleware/immer';

const useStore = create(
  devtools(
    persist(
      immer((set) => ({
        // State and actions
      })),
      { name: 'my-store' }
    ),
    { name: 'MyStore' }
  )
);
```

## Selectors

### Basic Selectors

```javascript
// BAD - Re-renders on ANY state change
function Component() {
  const store = useStore();
  return <div>{store.user.name}</div>;
}

// GOOD - Only re-renders when user changes
function Component() {
  const user = useStore((state) => state.user);
  return <div>{user.name}</div>;
}

// BETTER - Only re-renders when name changes
function Component() {
  const userName = useStore((state) => state.user?.name);
  return <div>{userName}</div>;
}
```

### Computed Selectors

```javascript
// Store with raw data
const useCartStore = create((set, get) => ({
  items: [],
  addItem: (item) => set((s) => ({ items: [...s.items, item] })),
}));

// Selector for computed value
const selectTotal = (state) =>
  state.items.reduce((sum, item) => sum + item.price * item.quantity, 0);

const selectItemCount = (state) =>
  state.items.reduce((sum, item) => sum + item.quantity, 0);

// Usage
function CartSummary() {
  const total = useCartStore(selectTotal);
  const count = useCartStore(selectItemCount);

  return <div>{count} items - ${total}</div>;
}
```

### Memoized Selectors (with shallow)

```javascript
import { shallow } from 'zustand/shallow';

// Select multiple values
function UserInfo() {
  const { name, email } = useStore(
    (state) => ({ name: state.name, email: state.email }),
    shallow // Shallow compare to prevent unnecessary re-renders
  );

  return <div>{name} - {email}</div>;
}

// Alternative: useShallow hook
import { useShallow } from 'zustand/react/shallow';

function UserInfo() {
  const { name, email } = useStore(
    useShallow((state) => ({ name: state.name, email: state.email }))
  );
}
```

## Async Patterns

### Loading States

```javascript
const useStore = create((set) => ({
  data: null,
  isLoading: false,
  error: null,

  fetchData: async () => {
    set({ isLoading: true, error: null });
    try {
      const response = await fetch('/api/data');
      const data = await response.json();
      set({ data, isLoading: false });
    } catch (error) {
      set({ error: error.message, isLoading: false });
    }
  },
}));
```

### Abort Controller

```javascript
const useStore = create((set, get) => ({
  data: null,
  abortController: null,

  fetchData: async () => {
    // Abort previous request
    const { abortController } = get();
    if (abortController) {
      abortController.abort();
    }

    // Create new controller
    const controller = new AbortController();
    set({ abortController: controller });

    try {
      const response = await fetch('/api/data', {
        signal: controller.signal,
      });
      const data = await response.json();
      set({ data, abortController: null });
    } catch (error) {
      if (error.name !== 'AbortError') {
        console.error(error);
      }
    }
  },
}));
```

## Subscriptions

### Subscribe to Changes

```javascript
// Subscribe outside component
const unsubscribe = useStore.subscribe(
  (state) => console.log('State changed:', state)
);

// Subscribe to specific slice
const unsubscribe = useStore.subscribe(
  (state) => state.user,
  (user, previousUser) => {
    if (user && !previousUser) {
      console.log('User logged in');
    }
  }
);

// Cleanup
unsubscribe();
```

### Transient Updates (No Re-render)

```javascript
const useStore = create((set, get) => ({
  position: { x: 0, y: 0 },

  // For high-frequency updates (e.g., mouse position)
  updatePosition: (x, y) => {
    useStore.setState({ position: { x, y } });
  },
}));

// Subscribe without re-rendering component
function Cursor() {
  const ref = useRef();

  useEffect(() => {
    return useStore.subscribe(
      (state) => state.position,
      (position) => {
        // Update DOM directly
        ref.current.style.transform = `translate(${position.x}px, ${position.y}px)`;
      }
    );
  }, []);

  return <div ref={ref} className="cursor" />;
}
```

## Server State vs Client State

**Key Rule:** Don't duplicate TanStack Query data in Zustand.

```javascript
// BAD - Duplicating server state
const useStore = create((set) => ({
  users: [], // This should be in TanStack Query!
  fetchUsers: async () => {
    const users = await api.getUsers();
    set({ users });
  },
}));

// GOOD - Zustand for client state only
const useUIStore = create((set) => ({
  // UI state
  sidebarOpen: false,
  activeTab: 'home',

  // User preferences
  theme: 'dark',
  fontSize: 'medium',

  // Temporary/derived state
  selectedItems: [],
  searchQuery: '',
}));

// Server state in TanStack Query
const { data: users } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
});
```

## Testing

```javascript
// Reset store between tests
const initialState = useStore.getState();

beforeEach(() => {
  useStore.setState(initialState);
});

// Mock store in tests
const mockStore = {
  user: { id: 1, name: 'Test' },
  setUser: jest.fn(),
};

jest.mock('./store', () => ({
  useStore: (selector) => selector(mockStore),
}));
```
