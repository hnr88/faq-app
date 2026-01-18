# React Patterns Expert

Expert guidance on React 19 patterns and best practices.

## Trigger

Use when writing React code or needing guidance on React patterns.

## React 19 Features

### useActionState (Form Actions)

Manage form submission state:

```javascript
import { useActionState } from 'react';

async function submitForm(previousState, formData) {
  const email = formData.get('email');

  try {
    await saveToServer({ email });
    return { success: true, message: 'Saved!' };
  } catch (error) {
    return { success: false, message: error.message };
  }
}

function SignupForm() {
  const [state, formAction, isPending] = useActionState(submitForm, null);

  return (
    <form action={formAction}>
      <input name="email" type="email" disabled={isPending} />
      <button type="submit" disabled={isPending}>
        {isPending ? 'Submitting...' : 'Submit'}
      </button>
      {state?.message && <p>{state.message}</p>}
    </form>
  );
}
```

### useFormStatus

Get form submission status in child components:

```javascript
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending, data, method, action } = useFormStatus();

  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Submitting...' : 'Submit'}
    </button>
  );
}

function Form() {
  return (
    <form action={submitAction}>
      <input name="email" />
      <SubmitButton /> {/* Must be inside <form> */}
    </form>
  );
}
```

### useOptimistic

Show optimistic UI updates:

```javascript
import { useOptimistic } from 'react';

function TodoList({ todos, addTodo }) {
  const [optimisticTodos, addOptimisticTodo] = useOptimistic(
    todos,
    (state, newTodo) => [...state, { ...newTodo, pending: true }]
  );

  async function handleAdd(formData) {
    const title = formData.get('title');
    const newTodo = { id: Date.now(), title };

    addOptimisticTodo(newTodo); // Show immediately
    await addTodo(newTodo);     // Actual server call
  }

  return (
    <form action={handleAdd}>
      <input name="title" />
      <button type="submit">Add</button>
      <ul>
        {optimisticTodos.map(todo => (
          <li key={todo.id} style={{ opacity: todo.pending ? 0.5 : 1 }}>
            {todo.title}
          </li>
        ))}
      </ul>
    </form>
  );
}
```

### use() Hook

Read resources in render:

```javascript
import { use, Suspense } from 'react';

// With Promises
function Comments({ commentsPromise }) {
  const comments = use(commentsPromise); // Suspends until resolved

  return (
    <ul>
      {comments.map(c => <li key={c.id}>{c.text}</li>)}
    </ul>
  );
}

function Page() {
  const commentsPromise = fetchComments();

  return (
    <Suspense fallback={<Loading />}>
      <Comments commentsPromise={commentsPromise} />
    </Suspense>
  );
}

// With Context (conditional reading)
function Theme({ children }) {
  if (someCondition) {
    const theme = use(ThemeContext); // Can be conditional!
    return <div className={theme}>{children}</div>;
  }
  return children;
}
```

## Component Patterns

### Composition Over Inheritance

```javascript
// BAD - Inheritance-like props
function Card({ type, title, content }) {
  if (type === 'warning') {
    return <div className="warning">...</div>;
  }
  if (type === 'info') {
    return <div className="info">...</div>;
  }
}

// GOOD - Composition with slots
function Card({ header, children, footer }) {
  return (
    <div className="card">
      {header && <div className="card-header">{header}</div>}
      <div className="card-body">{children}</div>
      {footer && <div className="card-footer">{footer}</div>}
    </div>
  );
}

// Usage
<Card
  header={<h2>Title</h2>}
  footer={<Button>Save</Button>}
>
  <p>Content here</p>
</Card>
```

### Compound Components

```javascript
const TabsContext = createContext();

function Tabs({ children, defaultTab }) {
  const [activeTab, setActiveTab] = useState(defaultTab);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      {children}
    </TabsContext.Provider>
  );
}

function TabList({ children }) {
  return <div className="tab-list">{children}</div>;
}

function Tab({ id, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);
  return (
    <button
      className={activeTab === id ? 'active' : ''}
      onClick={() => setActiveTab(id)}
    >
      {children}
    </button>
  );
}

function TabPanel({ id, children }) {
  const { activeTab } = useContext(TabsContext);
  return activeTab === id ? children : null;
}

// Attach sub-components
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

// Usage
<Tabs defaultTab="tab1">
  <Tabs.List>
    <Tabs.Tab id="tab1">Tab 1</Tabs.Tab>
    <Tabs.Tab id="tab2">Tab 2</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel id="tab1">Content 1</Tabs.Panel>
  <Tabs.Panel id="tab2">Content 2</Tabs.Panel>
</Tabs>
```

### Render Props

```javascript
function DataFetcher({ url, render }) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(url)
      .then(r => r.json())
      .then(data => {
        setData(data);
        setLoading(false);
      });
  }, [url]);

  return render({ data, loading });
}

// Usage
<DataFetcher
  url="/api/users"
  render={({ data, loading }) => (
    loading ? <Spinner /> : <UserList users={data} />
  )}
/>

// Modern alternative: Custom hook
function useData(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch(url).then(r => r.json()).then(d => {
      setData(d);
      setLoading(false);
    });
  }, [url]);

  return { data, loading };
}
```

## Custom Hook Patterns

### State + Logic Encapsulation

```javascript
function useToggle(initial = false) {
  const [value, setValue] = useState(initial);

  const toggle = useCallback(() => setValue(v => !v), []);
  const setTrue = useCallback(() => setValue(true), []);
  const setFalse = useCallback(() => setValue(false), []);

  return { value, toggle, setTrue, setFalse };
}

// Usage
function Modal() {
  const { value: isOpen, setTrue: open, setFalse: close } = useToggle();

  return (
    <>
      <button onClick={open}>Open</button>
      {isOpen && <Dialog onClose={close} />}
    </>
  );
}
```

### Derived State Hook

```javascript
function useFilteredList(items, filterFn) {
  return useMemo(() => items.filter(filterFn), [items, filterFn]);
}

// Usage
function UserList({ users }) {
  const [search, setSearch] = useState('');

  const filteredUsers = useFilteredList(
    users,
    useCallback(user => user.name.includes(search), [search])
  );

  return (
    <>
      <input value={search} onChange={e => setSearch(e.target.value)} />
      {filteredUsers.map(user => <UserCard key={user.id} user={user} />)}
    </>
  );
}
```

### Previous Value Hook

```javascript
function usePrevious(value) {
  const ref = useRef();

  useEffect(() => {
    ref.current = value;
  }, [value]);

  return ref.current;
}

// Usage
function Counter({ count }) {
  const prevCount = usePrevious(count);

  return (
    <div>
      Current: {count}, Previous: {prevCount}
    </div>
  );
}
```

## Error Boundaries

```javascript
import { Component } from 'react';

class ErrorBoundary extends Component {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
    // Send to error tracking service
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || <h1>Something went wrong</h1>;
    }
    return this.props.children;
  }
}

// Usage
<ErrorBoundary fallback={<ErrorPage />}>
  <App />
</ErrorBoundary>
```

## Suspense Patterns

```javascript
import { Suspense, lazy } from 'react';

// Lazy loading components
const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <HeavyComponent />
    </Suspense>
  );
}

// Nested suspense for progressive loading
function Dashboard() {
  return (
    <Suspense fallback={<PageSkeleton />}>
      <Header />
      <Suspense fallback={<SidebarSkeleton />}>
        <Sidebar />
      </Suspense>
      <Suspense fallback={<ContentSkeleton />}>
        <MainContent />
      </Suspense>
    </Suspense>
  );
}
```

## Event Handler Patterns

```javascript
// Prevent default
function Form() {
  const handleSubmit = (e) => {
    e.preventDefault();
    // Handle form
  };

  return <form onSubmit={handleSubmit}>...</form>;
}

// Pass data to handler
function List({ items }) {
  const handleClick = (id) => () => {
    console.log('Clicked:', id);
  };

  return items.map(item => (
    <button key={item.id} onClick={handleClick(item.id)}>
      {item.name}
    </button>
  ));
}

// Debounced handler
function Search() {
  const [query, setQuery] = useState('');

  const debouncedSearch = useMemo(
    () => debounce((q) => searchAPI(q), 300),
    []
  );

  const handleChange = (e) => {
    setQuery(e.target.value);
    debouncedSearch(e.target.value);
  };

  return <input value={query} onChange={handleChange} />;
}
```

## Ref Patterns

```javascript
// DOM access
function TextInput() {
  const inputRef = useRef(null);

  const focus = () => inputRef.current?.focus();

  return (
    <>
      <input ref={inputRef} />
      <button onClick={focus}>Focus</button>
    </>
  );
}

// Forwarding refs
const FancyInput = forwardRef((props, ref) => (
  <input ref={ref} className="fancy" {...props} />
));

// useImperativeHandle
const FancyInput = forwardRef((props, ref) => {
  const inputRef = useRef();

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
    clear: () => { inputRef.current.value = ''; },
  }));

  return <input ref={inputRef} {...props} />;
});
```
