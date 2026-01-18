# React Performance

Performance optimization patterns for React applications.

## Trigger

Use when optimizing component rendering or improving app performance.

## Preventing Re-renders

### React.memo

```javascript
// Basic memo - prevents re-render if props are equal
const ExpensiveComponent = memo(function ExpensiveComponent({ data }) {
  return <div>{/* expensive rendering */}</div>;
});

// With custom comparison
const ExpensiveComponent = memo(
  function ExpensiveComponent({ user, settings }) {
    return <div>{user.name}</div>;
  },
  (prevProps, nextProps) => {
    // Return true if props are equal (skip re-render)
    return prevProps.user.id === nextProps.user.id;
  }
);
```

### useMemo

```javascript
// Memoize expensive calculations
function DataTable({ data, sortKey }) {
  // Only recalculate when data or sortKey changes
  const sortedData = useMemo(() => {
    return [...data].sort((a, b) => a[sortKey] - b[sortKey]);
  }, [data, sortKey]);

  return <Table data={sortedData} />;
}

// Memoize objects passed to children
function Parent({ items }) {
  // Without memo: new object on every render
  // With memo: same object reference if items unchanged
  const config = useMemo(() => ({
    items,
    onSelect: handleSelect,
    formatter: formatItem,
  }), [items]);

  return <Child config={config} />;
}
```

### useCallback

```javascript
// Memoize callbacks passed to children
function Parent({ userId }) {
  // Stable reference for callback
  const handleClick = useCallback((itemId) => {
    console.log('Clicked:', itemId, 'for user:', userId);
  }, [userId]); // Only changes when userId changes

  return <ItemList onItemClick={handleClick} />;
}

// Common pattern with memo
const Button = memo(function Button({ onClick, label }) {
  console.log('Button rendered');
  return <button onClick={onClick}>{label}</button>;
});

function Form() {
  const [count, setCount] = useState(0);

  // Without useCallback: Button re-renders on every count change
  // With useCallback: Button only renders once
  const handleSubmit = useCallback(() => {
    submitForm();
  }, []);

  return (
    <>
      <span>{count}</span>
      <button onClick={() => setCount(c => c + 1)}>Increment</button>
      <Button onClick={handleSubmit} label="Submit" />
    </>
  );
}
```

## Code Splitting

### Route-Based Splitting

```javascript
import { lazy, Suspense } from 'react';

// Lazy load components
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));
const Profile = lazy(() => import('./pages/Profile'));

function App() {
  return (
    <Suspense fallback={<PageLoader />}>
      <Routes>
        <Route path="/dashboard" element={<Dashboard />} />
        <Route path="/settings" element={<Settings />} />
        <Route path="/profile" element={<Profile />} />
      </Routes>
    </Suspense>
  );
}
```

### Component-Based Splitting

```javascript
// Split heavy components
const HeavyChart = lazy(() => import('./components/HeavyChart'));
const RichTextEditor = lazy(() => import('./components/RichTextEditor'));

function Page() {
  const [showEditor, setShowEditor] = useState(false);

  return (
    <div>
      <h1>Page</h1>

      <Suspense fallback={<ChartSkeleton />}>
        <HeavyChart data={data} />
      </Suspense>

      <button onClick={() => setShowEditor(true)}>Edit</button>

      {showEditor && (
        <Suspense fallback={<EditorSkeleton />}>
          <RichTextEditor />
        </Suspense>
      )}
    </div>
  );
}
```

### Named Exports with Lazy

```javascript
// For named exports, create intermediate module
// heavyComponent.js
export { HeavyComponent } from './HeavyComponentImpl';

// Or inline:
const HeavyComponent = lazy(() =>
  import('./components').then((module) => ({
    default: module.HeavyComponent,
  }))
);
```

## List Virtualization

### React Window

```javascript
import { FixedSizeList } from 'react-window';

function VirtualList({ items }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      {items[index].name}
    </div>
  );

  return (
    <FixedSizeList
      height={400}
      width="100%"
      itemCount={items.length}
      itemSize={50} // Row height in pixels
    >
      {Row}
    </FixedSizeList>
  );
}
```

### Variable Size List

```javascript
import { VariableSizeList } from 'react-window';

function VirtualList({ items }) {
  const getItemSize = (index) => {
    // Return dynamic height based on content
    return items[index].content.length > 100 ? 80 : 50;
  };

  return (
    <VariableSizeList
      height={400}
      width="100%"
      itemCount={items.length}
      itemSize={getItemSize}
    >
      {({ index, style }) => (
        <div style={style}>{items[index].content}</div>
      )}
    </VariableSizeList>
  );
}
```

## Avoiding Common Performance Issues

### Inline Objects and Functions

```javascript
// BAD - Creates new object/function every render
function Component() {
  return (
    <Child
      style={{ color: 'red' }}  // New object every render!
      onClick={() => doSomething()}  // New function every render!
    />
  );
}

// GOOD - Stable references
const style = { color: 'red' };

function Component() {
  const handleClick = useCallback(() => doSomething(), []);

  return <Child style={style} onClick={handleClick} />;
}
```

### Context Performance

```javascript
// BAD - All consumers re-render on any change
const AppContext = createContext();

function App() {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('dark');
  const [language, setLanguage] = useState('en');

  // New object every render!
  return (
    <AppContext.Provider value={{ user, theme, language, setUser, setTheme }}>
      {children}
    </AppContext.Provider>
  );
}

// GOOD - Split contexts by update frequency
const UserContext = createContext();
const ThemeContext = createContext();

function App() {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('dark');

  // Memoize context values
  const userValue = useMemo(() => ({ user, setUser }), [user]);
  const themeValue = useMemo(() => ({ theme, setTheme }), [theme]);

  return (
    <UserContext.Provider value={userValue}>
      <ThemeContext.Provider value={themeValue}>
        {children}
      </ThemeContext.Provider>
    </UserContext.Provider>
  );
}
```

### State Colocation

```javascript
// BAD - Global state for local concern
const useStore = create((set) => ({
  searchQuery: '', // Only used in SearchBar!
  setSearchQuery: (query) => set({ searchQuery: query }),
}));

// GOOD - Colocate state with component that uses it
function SearchBar() {
  const [query, setQuery] = useState('');

  return <input value={query} onChange={(e) => setQuery(e.target.value)} />;
}
```

## Debouncing and Throttling

```javascript
// Debounce: Wait for pause in calls
function SearchInput() {
  const [query, setQuery] = useState('');

  const debouncedSearch = useMemo(
    () => debounce((q) => performSearch(q), 300),
    []
  );

  const handleChange = (e) => {
    setQuery(e.target.value);
    debouncedSearch(e.target.value);
  };

  return <input value={query} onChange={handleChange} />;
}

// Throttle: Limit call frequency
function ScrollTracker() {
  const throttledUpdate = useMemo(
    () => throttle((position) => updatePosition(position), 100),
    []
  );

  useEffect(() => {
    const handleScroll = () => throttledUpdate(window.scrollY);
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, [throttledUpdate]);
}
```

## Measuring Performance

### React DevTools Profiler

```javascript
// Enable in development
// Open React DevTools > Profiler tab
// Record and analyze component renders
```

### Web Vitals

```javascript
import { getCLS, getFID, getLCP } from 'web-vitals';

getCLS(console.log);  // Cumulative Layout Shift
getFID(console.log);  // First Input Delay
getLCP(console.log);  // Largest Contentful Paint
```

### Console Profiling

```javascript
function ExpensiveComponent({ data }) {
  console.time('ExpensiveComponent render');

  // ... component logic

  console.timeEnd('ExpensiveComponent render');

  return <div>...</div>;
}
```

## Performance Checklist

1. **Memoize expensive calculations** with `useMemo`
2. **Memoize callbacks** passed to children with `useCallback`
3. **Memoize components** that receive stable props with `memo`
4. **Split code** by routes and heavy components
5. **Virtualize long lists** with react-window
6. **Avoid inline objects/functions** in JSX
7. **Split contexts** by update frequency
8. **Colocate state** near where it's used
9. **Debounce/throttle** expensive operations
10. **Measure before optimizing** - use Profiler

## When NOT to Optimize

- **Premature optimization** - Measure first
- **Small components** - Memo overhead may exceed benefit
- **Rarely rendered** - If it renders once, don't optimize
- **Development only** - Test in production build
