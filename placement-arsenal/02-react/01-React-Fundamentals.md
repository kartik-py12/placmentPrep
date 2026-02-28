# ⚛️ React Fundamentals — The Core Engine

> [!tip] **If someone asks "Explain React", you should be able to talk for 5 minutes straight without hesitation.**

---

## 1. What is React?

A **JavaScript library** for building user interfaces. NOT a framework.

**Key ideas:**
- **Declarative** — Describe WHAT the UI should look like, React figures out HOW
- **Component-based** — Build encapsulated pieces, compose them
- **Virtual DOM** — Efficient updates by diffing virtual trees
- **Unidirectional data flow** — Parent → Child (via props)

```mermaid
flowchart LR
    A["State Change"] --> B["Re-render Virtual DOM"]
    B --> C["Diff with Previous VDOM"]
    C --> D["Patch Real DOM<br/>(minimum changes)"]
    
    style A fill:#3b82f6,color:#fff
    style D fill:#22c55e,color:#000
```

---

## 2. JSX — The Syntax

JSX is **syntactic sugar** for `React.createElement()`.

```jsx
// What you write:
const element = <h1 className="title">Hello, {name}!</h1>;

// What Babel compiles it to:
const element = React.createElement(
    "h1",
    { className: "title" },
    "Hello, ",
    name,
    "!"
);

// What it produces (React Element = plain object):
{
    type: "h1",
    props: {
        className: "title",
        children: ["Hello, ", "Kartik", "!"]
    }
}
```

### JSX Rules
```jsx
// 1. Return ONE root element (use Fragment to avoid extra div)
return (
    <>
        <h1>Title</h1>
        <p>Body</p>
    </>
);

// 2. Close all tags
<img src="..." />   // self-closing
<br />

// 3. camelCase for HTML attributes
className   // not class
htmlFor     // not for
onClick     // not onclick
tabIndex    // not tabindex

// 4. JS expressions in {curly braces}
<p>{user.name}</p>
<p>{isAdmin ? "Admin" : "User"}</p>
<ul>{items.map(i => <li key={i.id}>{i.name}</li>)}</ul>

// 5. Style as object
<div style={{ color: "red", fontSize: "16px" }}></div>

// 6. Conditional rendering
{isLoggedIn && <Dashboard />}
{error ? <Error msg={error} /> : <Data />}
```

---

## 3. Components

### Function Components (USE THESE — Class components are legacy)

```jsx
// Simple component
function Greeting({ name }) {
    return <h1>Hello, {name}!</h1>;
}

// Arrow function
const Greeting = ({ name }) => <h1>Hello, {name}!</h1>;

// With default props
function Button({ label = "Click", variant = "primary", onClick }) {
    return (
        <button className={`btn btn-${variant}`} onClick={onClick}>
            {label}
        </button>
    );
}
```

### Class Components (Know for interviews, don't use in new code)

```jsx
class Greeting extends React.Component {
    constructor(props) {
        super(props);
        this.state = { count: 0 };
    }
    
    componentDidMount() { /* after first render */ }
    componentDidUpdate(prevProps, prevState) { /* after re-render */ }
    componentWillUnmount() { /* cleanup */ }
    shouldComponentUpdate(nextProps, nextState) { return true; }
    
    render() {
        return <h1>Hello, {this.props.name}! Count: {this.state.count}</h1>;
    }
}
```

---

## 4. Props vs State

```mermaid
flowchart TB
    subgraph "Props (READ ONLY)"
        P1["Passed from parent"]
        P2["Immutable in child"]
        P3["Triggers re-render if changed"]
    end
    subgraph "State (MUTABLE)"
        S1["Owned by component"]
        S2["Changed via setState/useState"]
        S3["Triggers re-render on change"]
    end
    
    style P1 fill:#3b82f6,color:#fff
    style S1 fill:#22c55e,color:#000
```

```jsx
// Props = external configuration
<UserCard name="Kartik" role="admin" />

// State = internal data
const [count, setCount] = useState(0);
```

### Prop Drilling Problem
```
App → Layout → Sidebar → UserMenu → Avatar → (needs user data)
```
> Solution: Context API, Redux, or Zustand (covered in State Management file)

---

## 5. Rendering & Lists

### Lists & Keys

```jsx
function TodoList({ todos }) {
    return (
        <ul>
            {todos.map(todo => (
                <li key={todo.id}>  {/* key = unique stable identifier */}
                    {todo.text}
                </li>
            ))}
        </ul>
    );
}
```

> [!danger] **NEVER use index as key if the list can be reordered, filtered, or items added/removed.** Use a unique ID. Using index causes bugs with component state.

### Conditional Rendering Patterns

```jsx
// 1. && operator (short-circuit)
{isAdmin && <AdminPanel />}

// 2. Ternary
{isLoading ? <Spinner /> : <Content />}

// 3. Early return
function Dashboard({ user }) {
    if (!user) return <LoginPrompt />;
    if (user.isBanned) return <BannedMessage />;
    return <MainDashboard user={user} />;
}

// 4. Object lookup (instead of long switch)
const StatusIcon = {
    success: <CheckIcon />,
    error: <ErrorIcon />,
    loading: <Spinner />,
};
return StatusIcon[status] || <DefaultIcon />;
```

---

## 6. Events

```jsx
function Form() {
    const [value, setValue] = useState("");
    
    const handleSubmit = (e) => {
        e.preventDefault();  // prevent page reload
        console.log("Submitted:", value);
    };
    
    const handleChange = (e) => {
        setValue(e.target.value);
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <input 
                value={value} 
                onChange={handleChange}
                placeholder="Type here..."
            />
            <button type="submit">Submit</button>
        </form>
    );
}
```

### Synthetic Events
React wraps native events in **SyntheticEvent** for cross-browser compatibility.
- Same interface as native events
- Events are **pooled** (reused) — don't access event asynchronously without `e.persist()` (React 16) or it's fine in React 17+

---

## 7. Component Lifecycle (Class → Hooks Mapping)

```mermaid
flowchart TD
    subgraph "Mounting"
        A["constructor"] --> B["render"]
        B --> C["componentDidMount"]
    end
    subgraph "Updating"
        D["shouldComponentUpdate"] --> E["render"]
        E --> F["componentDidUpdate"]
    end
    subgraph "Unmounting"
        G["componentWillUnmount"]
    end
    
    style A fill:#22c55e,color:#000
    style D fill:#eab308,color:#000
    style G fill:#dc2626,color:#fff
```

| Class Lifecycle | Hook Equivalent |
|---|---|
| `constructor` | `useState` initializer |
| `componentDidMount` | `useEffect(() => {}, [])` |
| `componentDidUpdate` | `useEffect(() => {}, [deps])` |
| `componentWillUnmount` | `useEffect(() => { return cleanup }, [])` |
| `shouldComponentUpdate` | `React.memo` |

---

## 8. Forms — Controlled vs Uncontrolled

### Controlled (React owns the data)
```jsx
function ControlledInput() {
    const [value, setValue] = useState("");
    return (
        <input value={value} onChange={e => setValue(e.target.value)} />
    );
}
```

### Uncontrolled (DOM owns the data)
```jsx
function UncontrolledInput() {
    const inputRef = useRef(null);
    const handleSubmit = () => {
        console.log(inputRef.current.value); // read from DOM directly
    };
    return <input ref={inputRef} defaultValue="" />;
}
```

> [!tip] **Use controlled for most cases.** Uncontrolled is useful for file inputs, quick integrations with non-React code.

---

## 9. Children & Composition

```jsx
// children prop
function Card({ title, children }) {
    return (
        <div className="card">
            <h2>{title}</h2>
            <div className="card-body">{children}</div>
        </div>
    );
}

// Usage
<Card title="Profile">
    <Avatar />
    <UserInfo />
</Card>

// Render slots (named children)
function Layout({ header, sidebar, children }) {
    return (
        <div className="layout">
            <header>{header}</header>
            <aside>{sidebar}</aside>
            <main>{children}</main>
        </div>
    );
}

<Layout 
    header={<Navbar />} 
    sidebar={<SideMenu />}
>
    <Dashboard />
</Layout>
```

---

## 🔨 TYPE-IT Drills

### Drill 1: Create a Counter component with useState
<details><summary>Answer</summary>

```jsx
function Counter() {
    const [count, setCount] = useState(0);
    return (
        <div>
            <p>Count: {count}</p>
            <button onClick={() => setCount(c => c + 1)}>+</button>
            <button onClick={() => setCount(c => c - 1)}>-</button>
            <button onClick={() => setCount(0)}>Reset</button>
        </div>
    );
}
```
</details>

### Drill 2: Create a controlled form (name + email + submit)
<details><summary>Answer</summary>

```jsx
function ContactForm() {
    const [form, setForm] = useState({ name: "", email: "" });
    
    const handleChange = (e) => {
        setForm(prev => ({ ...prev, [e.target.name]: e.target.value }));
    };
    
    const handleSubmit = (e) => {
        e.preventDefault();
        console.log(form);
    };
    
    return (
        <form onSubmit={handleSubmit}>
            <input name="name" value={form.name} onChange={handleChange} placeholder="Name" />
            <input name="email" value={form.email} onChange={handleChange} placeholder="Email" />
            <button type="submit">Submit</button>
        </form>
    );
}
```
</details>

### Drill 3: Render a filterable list
<details><summary>Answer</summary>

```jsx
function FilterableList({ items }) {
    const [query, setQuery] = useState("");
    
    const filtered = items.filter(item =>
        item.name.toLowerCase().includes(query.toLowerCase())
    );
    
    return (
        <div>
            <input
                value={query}
                onChange={e => setQuery(e.target.value)}
                placeholder="Search..."
            />
            <ul>
                {filtered.map(item => (
                    <li key={item.id}>{item.name}</li>
                ))}
            </ul>
            {filtered.length === 0 && <p>No results found.</p>}
        </div>
    );
}
```
</details>

---

#react #fundamentals #placement-arsenal
