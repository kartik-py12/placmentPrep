# ⚡ React Patterns & Performance — Advanced Interview Topics

---

## 1. React.memo — Prevent Unnecessary Re-renders

```jsx
// Without memo: Child re-renders every time Parent re-renders
// With memo: Child only re-renders when its PROPS change

const ExpensiveList = React.memo(function ExpensiveList({ items }) {
    console.log("Rendering ExpensiveList");
    return <ul>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>;
});

// Custom comparison (default = shallow comparison)
const UserCard = React.memo(
    function UserCard({ user }) {
        return <div>{user.name} ({user.age})</div>;
    },
    (prevProps, nextProps) => {
        // Return true to SKIP re-render
        return prevProps.user.id === nextProps.user.id
            && prevProps.user.name === nextProps.user.name;
    }
);
```

> [!warning] **`React.memo` only works if you also stabilize function props with `useCallback` and object props with `useMemo`.** Otherwise the child still re-renders because `{} !== {}`.

---

## 2. Higher-Order Components (HOC)

A function that takes a component, returns an enhanced component.

```jsx
// HOC: Add loading state to any component
function withLoading(WrappedComponent) {
    return function WithLoadingComponent({ isLoading, ...props }) {
        if (isLoading) return <Spinner />;
        return <WrappedComponent {...props} />;
    };
}

// Usage
const UserListWithLoading = withLoading(UserList);
<UserListWithLoading isLoading={loading} users={users} />

// HOC: Add auth check
function withAuth(WrappedComponent) {
    return function WithAuthComponent(props) {
        const { isAuthenticated } = useAuth();
        if (!isAuthenticated) return <Navigate to="/login" />;
        return <WrappedComponent {...props} />;
    };
}
```

> [!tip] **Modern alternative**: Custom hooks have mostly replaced HOCs. But know HOCs for interviews — they still appear in legacy code and questions.

---

## 3. Render Props

A component that takes a **function as prop** and calls it to determine what to render.

```jsx
// Render prop: Mouse tracker
function MouseTracker({ render }) {
    const [pos, setPos] = useState({ x: 0, y: 0 });
    
    const handleMove = (e) => {
        setPos({ x: e.clientX, y: e.clientY });
    };
    
    return (
        <div onMouseMove={handleMove} style={{ height: "100vh" }}>
            {render(pos)}
        </div>
    );
}

// Usage
<MouseTracker render={({ x, y }) => (
    <p>Mouse at ({x}, {y})</p>
)} />

// Children as function (same pattern)
<MouseTracker>
    {({ x, y }) => <Cursor x={x} y={y} />}
</MouseTracker>
```

---

## 4. Compound Components

Components that work together, sharing implicit state.

```jsx
const TabContext = createContext();

function Tabs({ children, defaultTab }) {
    const [active, setActive] = useState(defaultTab);
    return (
        <TabContext.Provider value={{ active, setActive }}>
            <div className="tabs">{children}</div>
        </TabContext.Provider>
    );
}

function TabList({ children }) {
    return <div className="tab-list">{children}</div>;
}

function Tab({ value, children }) {
    const { active, setActive } = useContext(TabContext);
    return (
        <button
            className={active === value ? "active" : ""}
            onClick={() => setActive(value)}
        >
            {children}
        </button>
    );
}

function TabPanel({ value, children }) {
    const { active } = useContext(TabContext);
    return active === value ? <div>{children}</div> : null;
}

// Usage — clean, declarative API
<Tabs defaultTab="tab1">
    <TabList>
        <Tab value="tab1">Profile</Tab>
        <Tab value="tab2">Settings</Tab>
    </TabList>
    <TabPanel value="tab1"><ProfilePage /></TabPanel>
    <TabPanel value="tab2"><SettingsPage /></TabPanel>
</Tabs>
```

---

## 5. Virtual DOM & Reconciliation

```mermaid
flowchart TD
    A["State/Props Change"] --> B["Create New Virtual DOM Tree"]
    B --> C["Diff Algorithm (Reconciliation)"]
    C --> D{"Same type<br/>element?"}
    D -->|Yes| E["Update attributes/props only"]
    D -->|No| F["Destroy old, create new subtree"]
    E --> G["Recurse on children"]
    F --> G
    G --> H["Batch DOM Updates"]
    H --> I["Paint to Screen"]
    
    style A fill:#3b82f6,color:#fff
    style C fill:#eab308,color:#000
    style H fill:#22c55e,color:#000
```

### Key Points for Interviews

1. **Virtual DOM** = Lightweight JS object representation of real DOM
2. **Diffing** = O(n) heuristic algorithm (not O(n³) like generic tree diff)
3. **Two assumptions** make it O(n):
   - Different element types → completely different trees
   - `key` prop helps identify which children are same across renders
4. **Batching** = Multiple state updates in same event handler → single re-render
5. **Fiber** = React's reconciliation engine (introduced in React 16)
   - Can pause, abort, and resume work
   - Enables concurrent features (Suspense, Transitions)

---

## 6. React.lazy & Suspense (Code Splitting)

```jsx
import { lazy, Suspense } from "react";

// Lazy load components
const Dashboard = lazy(() => import("./Dashboard"));
const Settings = lazy(() => import("./Settings"));

function App() {
    return (
        <Suspense fallback={<Spinner />}>
            <Routes>
                <Route path="/" element={<Dashboard />} />
                <Route path="/settings" element={<Settings />} />
            </Routes>
        </Suspense>
    );
}
```

---

## 7. Error Boundaries

```jsx
class ErrorBoundary extends React.Component {
    state = { hasError: false, error: null };
    
    static getDerivedStateFromError(error) {
        return { hasError: true, error };
    }
    
    componentDidCatch(error, errorInfo) {
        console.error("Error caught:", error, errorInfo);
        // Send to error tracking service
    }
    
    render() {
        if (this.state.hasError) {
            return (
                <div>
                    <h1>Something went wrong.</h1>
                    <button onClick={() => this.setState({ hasError: false })}>
                        Try Again
                    </button>
                </div>
            );
        }
        return this.props.children;
    }
}

// Usage
<ErrorBoundary>
    <FeatureComponent />
</ErrorBoundary>
```

> [!warning] **Error boundaries must be class components** — no hook equivalent yet. They catch errors in rendering, lifecycle, and constructors (NOT in event handlers or async code).

---

## 8. Performance Checklist

```mermaid
flowchart TD
    P1["🔍 Identify slow renders<br/>(React DevTools Profiler)"]
    P2["🧠 Memoize expensive<br/>computations (useMemo)"]
    P3["📌 Stabilize callbacks<br/>(useCallback)"]
    P4["🛡️ Wrap pure children<br/>(React.memo)"]
    P5["✂️ Code split routes<br/>(React.lazy)"]
    P6["📋 Use key correctly<br/>(stable unique IDs)"]
    P7["🔀 Virtualize long lists<br/>(react-window)"]
    P8["📦 Avoid inline objects<br/>in JSX props"]
    
    P1 --> P2 --> P3 --> P4 --> P5 --> P6 --> P7 --> P8
```

### Anti-Patterns to Avoid

```jsx
// ❌ Inline object → new reference every render
<Child style={{ color: "red" }} />

// ✅ Move outside or useMemo
const style = useMemo(() => ({ color: "red" }), []);
<Child style={style} />

// ❌ Inline function → new reference every render
<Child onClick={() => handleClick(id)} />

// ✅ useCallback or pass id as prop
const handleItemClick = useCallback(() => handleClick(id), [id]);
<Child onClick={handleItemClick} />

// ❌ Deriving state from props in useEffect
useEffect(() => {
    setFullName(`${firstName} ${lastName}`);
}, [firstName, lastName]);

// ✅ Just compute it during render
const fullName = `${firstName} ${lastName}`;

// ❌ Index as key with dynamic lists
{items.map((item, i) => <Item key={i} />)} // ❌

// ✅ Unique ID as key
{items.map(item => <Item key={item.id} />)} // ✅
```

---

## 9. React Router (v6) Quick Reference

```jsx
import { BrowserRouter, Routes, Route, Link, useParams, useNavigate, Navigate, Outlet } from "react-router-dom";

function App() {
    return (
        <BrowserRouter>
            <nav>
                <Link to="/">Home</Link>
                <Link to="/about">About</Link>
            </nav>
            <Routes>
                <Route path="/" element={<Home />} />
                <Route path="/about" element={<About />} />
                <Route path="/users/:id" element={<UserProfile />} />
                <Route path="/dashboard" element={<ProtectedRoute />}>
                    <Route index element={<DashHome />} />
                    <Route path="settings" element={<Settings />} />
                </Route>
                <Route path="*" element={<NotFound />} />
            </Routes>
        </BrowserRouter>
    );
}

// Dynamic params
function UserProfile() {
    const { id } = useParams();
    return <h1>User {id}</h1>;
}

// Programmatic navigation
function LoginForm() {
    const navigate = useNavigate();
    const handleSubmit = async () => {
        await login();
        navigate("/dashboard", { replace: true });
    };
}

// Protected route
function ProtectedRoute() {
    const { isAuthenticated } = useAuth();
    return isAuthenticated ? <Outlet /> : <Navigate to="/login" />;
}
```

---

## 🔨 TYPE-IT Drills

### Drill 1: Build a HOC that adds a `createdAt` timestamp prop
<details><summary>Answer</summary>

```jsx
function withTimestamp(WrappedComponent) {
    return function WithTimestampComponent(props) {
        const createdAt = useMemo(() => new Date().toISOString(), []);
        return <WrappedComponent {...props} createdAt={createdAt} />;
    };
}
```
</details>

### Drill 2: Build an ErrorBoundary class component
<details><summary>Answer</summary>

```jsx
class ErrorBoundary extends React.Component {
    state = { hasError: false };
    
    static getDerivedStateFromError(error) {
        return { hasError: true };
    }
    
    componentDidCatch(error, info) {
        console.error(error, info);
    }
    
    render() {
        if (this.state.hasError) {
            return <h1>Something went wrong.</h1>;
        }
        return this.props.children;
    }
}
```
</details>

### Drill 3: Create a ProtectedRoute component
<details><summary>Answer</summary>

```jsx
function ProtectedRoute({ children }) {
    const { isAuthenticated } = useAuth();
    if (!isAuthenticated) return <Navigate to="/login" replace />;
    return children || <Outlet />;
}
```
</details>

---

#react #patterns #performance #placement-arsenal
