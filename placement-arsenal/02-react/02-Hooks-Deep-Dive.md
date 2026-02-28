# 🪝 Hooks Deep Dive — The Modern React Engine

> [!danger] **Hooks are 70% of React interviews. Master every one.**

---

## Rules of Hooks

```mermaid
flowchart TD
    R1["✅ Call at TOP LEVEL only<br/>Never inside loops, conditions, nested functions"]
    R2["✅ Call ONLY in React function components or custom hooks"]
    R3["❌ Never call in regular functions, class components, or event handlers"]
    
    style R1 fill:#22c55e,color:#000
    style R2 fill:#22c55e,color:#000
    style R3 fill:#dc2626,color:#fff
```

---

## 1. `useState`

```jsx
const [state, setState] = useState(initialValue);

// Direct update
setState(newValue);

// Functional update (use when new state depends on old state!)
setState(prev => prev + 1);

// Lazy initialization (expensive computation runs only once)
const [data, setData] = useState(() => computeExpensiveValue());
```

### Gotchas

```jsx
// ❌ State updates are ASYNC — you don't get new value immediately
const [count, setCount] = useState(0);
setCount(count + 1);
console.log(count); // Still 0!

// ❌ Object/Array — must create new reference
setUser({ ...user, name: "New Name" });     // ✅ spread
setItems([...items, newItem]);               // ✅ spread
setItems(prev => prev.filter(i => i.id !== id)); // ✅ functional

// ❌ NEVER mutate directly
user.name = "New";  // ❌
setUser(user);      // ❌ React won't re-render (same reference!)
```

### State Batching (React 18+)
```jsx
// React 18 batches ALL state updates (even in promises, timeouts)
function handleClick() {
    setCount(c => c + 1);
    setFlag(f => !f);
    // Only ONE re-render! (batched)
}
```

---

## 2. `useEffect`

```jsx
useEffect(() => {
    // Side effect code
    
    return () => {
        // Cleanup (runs before next effect or unmount)
    };
}, [dependencies]);
```

### The 3 Patterns

```mermaid
flowchart LR
    subgraph "Pattern 1: Run ONCE (Mount)"
        A["useEffect(() => { ... }, [])"]
    end
    subgraph "Pattern 2: Run on CHANGE"
        B["useEffect(() => { ... }, [dep1, dep2])"]
    end
    subgraph "Pattern 3: Run EVERY render"
        C["useEffect(() => { ... })"]
    end
    
    style A fill:#22c55e,color:#000
    style B fill:#3b82f6,color:#fff
    style C fill:#dc2626,color:#fff
```

### Common Use Cases

```jsx
// 1. API call on mount
useEffect(() => {
    const fetchData = async () => {
        const res = await fetch("/api/users");
        const data = await res.json();
        setUsers(data);
    };
    fetchData();
}, []);

// 2. Subscribe + cleanup
useEffect(() => {
    const handler = (e) => console.log(e.key);
    window.addEventListener("keydown", handler);
    return () => window.removeEventListener("keydown", handler);
}, []);

// 3. Sync with prop/state change
useEffect(() => {
    document.title = `(${count}) My App`;
}, [count]);

// 4. Debounced search
useEffect(() => {
    const timer = setTimeout(() => {
        search(query);
    }, 300);
    return () => clearTimeout(timer);
}, [query]);
```

### Gotchas

```jsx
// ❌ Infinite loop — object/array as dependency
useEffect(() => {
    // This runs EVERY render because {} !== {} (new reference)
}, [{ name: "Kartik" }]); // ❌

// ✅ Fix: use specific primitive values
useEffect(() => { ... }, [user.name, user.id]);

// ❌ Forgetting cleanup → memory leaks
useEffect(() => {
    const interval = setInterval(() => tick(), 1000);
    // If you don't return cleanup, interval runs forever!
    return () => clearInterval(interval);
}, []);

// ❌ Async function as effect callback
useEffect(async () => { ... }, []); // ❌ Effects can't return promises

// ✅ Fix: define async inside
useEffect(() => {
    const load = async () => { ... };
    load();
}, []);
```

---

## 3. `useRef`

Gives you a **mutable container** that persists across renders WITHOUT causing re-renders.

```jsx
// 1. DOM reference
function TextInput() {
    const inputRef = useRef(null);
    
    const focusInput = () => {
        inputRef.current.focus();
    };
    
    return (
        <>
            <input ref={inputRef} />
            <button onClick={focusInput}>Focus</button>
        </>
    );
}

// 2. Store previous value
function usePrevious(value) {
    const ref = useRef();
    useEffect(() => {
        ref.current = value;
    });
    return ref.current;
}

// 3. Store mutable value without re-render (like instance variable)
function Timer() {
    const intervalRef = useRef(null);
    
    const start = () => {
        intervalRef.current = setInterval(() => console.log("tick"), 1000);
    };
    const stop = () => clearInterval(intervalRef.current);
    
    return (
        <>
            <button onClick={start}>Start</button>
            <button onClick={stop}>Stop</button>
        </>
    );
}
```

> [!tip] **`useRef` vs `useState`**: Use `useRef` when you need to store a value that SHOULDN'T trigger a re-render when it changes (timer IDs, DOM elements, previous values).

---

## 4. `useMemo` & `useCallback`

### `useMemo` — Memoize a **VALUE**

```jsx
const expensiveValue = useMemo(() => {
    return computeExpensiveValue(a, b);
}, [a, b]); // Only recomputes when a or b changes
```

### `useCallback` — Memoize a **FUNCTION**

```jsx
const handleClick = useCallback(() => {
    doSomething(a, b);
}, [a, b]); // Same function reference unless a or b changes
```

### When to Use

```mermaid
flowchart TD
    Q1{"Is the computation<br/>expensive?"} -->|Yes| USE_MEMO["useMemo"]
    Q1 -->|No| Q2{"Are you passing a<br/>callback to a<br/>memoized child?"}
    Q2 -->|Yes| USE_CB["useCallback"]
    Q2 -->|No| SKIP["Don't optimize<br/>prematurely!"]
    
    style USE_MEMO fill:#3b82f6,color:#fff
    style USE_CB fill:#22c55e,color:#000
    style SKIP fill:#dc2626,color:#fff
```

```jsx
// useMemo: Expensive filtering
function ProductList({ products, query }) {
    const filtered = useMemo(() => 
        products.filter(p => p.name.toLowerCase().includes(query.toLowerCase())),
        [products, query]
    );
    
    return <ul>{filtered.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}

// useCallback: Stable reference for child
function Parent() {
    const [count, setCount] = useState(0);
    
    const increment = useCallback(() => {
        setCount(c => c + 1);  // functional update so no dependency on count
    }, []); // stable reference!
    
    return <Child onClick={increment} />;
}

const Child = React.memo(({ onClick }) => {
    console.log("Child rendered");
    return <button onClick={onClick}>Click</button>;
});
```

---

## 5. `useReducer`

**Like useState but for complex state logic.**

```jsx
const [state, dispatch] = useReducer(reducer, initialState);

// Reducer function (pure!)
function reducer(state, action) {
    switch (action.type) {
        case "INCREMENT": return { ...state, count: state.count + 1 };
        case "DECREMENT": return { ...state, count: state.count - 1 };
        case "SET":       return { ...state, count: action.payload };
        case "RESET":     return initialState;
        default:          throw new Error(`Unknown: ${action.type}`);
    }
}

const initialState = { count: 0 };

function Counter() {
    const [state, dispatch] = useReducer(reducer, initialState);
    
    return (
        <div>
            <p>{state.count}</p>
            <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
            <button onClick={() => dispatch({ type: "DECREMENT" })}>-</button>
            <button onClick={() => dispatch({ type: "SET", payload: 100 })}>Set 100</button>
            <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
        </div>
    );
}
```

### useState vs useReducer

| Feature | useState | useReducer |
|---------|----------|------------|
| Simple state | ✅ | Overkill |
| Complex state (nested) | Hard | ✅ |
| Multiple related updates | Messy | ✅ |
| State logic testing | Hard | Easy (pure function) |
| Form state | OK | ✅ Better |

---

## 6. `useContext`

```jsx
// 1. Create
const ThemeContext = createContext("light");

// 2. Provide
function App() {
    const [theme, setTheme] = useState("dark");
    return (
        <ThemeContext.Provider value={{ theme, setTheme }}>
            <Main />
        </ThemeContext.Provider>
    );
}

// 3. Consume
function Button() {
    const { theme, setTheme } = useContext(ThemeContext);
    return (
        <button className={theme} onClick={() => setTheme(t => t === "dark" ? "light" : "dark")}>
            Toggle ({theme})
        </button>
    );
}
```

> [!warning] **Context re-renders ALL consumers when value changes.** For frequent updates (mouse position, form inputs), consider splitting contexts or using state management libs.

---

## 7. Other Hooks

### `useLayoutEffect`
```jsx
// Runs SYNCHRONOUSLY after DOM mutation, before paint
// Use for DOM measurements, preventing flicker
useLayoutEffect(() => {
    const { height } = ref.current.getBoundingClientRect();
    setHeight(height);
}, []);
```

### `useId` (React 18+)
```jsx
function FormField({ label }) {
    const id = useId(); // Generates unique ID, SSR-safe
    return (
        <>
            <label htmlFor={id}>{label}</label>
            <input id={id} />
        </>
    );
}
```

### `useTransition` (React 18+)
```jsx
function Search() {
    const [query, setQuery] = useState("");
    const [results, setResults] = useState([]);
    const [isPending, startTransition] = useTransition();
    
    const handleChange = (e) => {
        setQuery(e.target.value); // Urgent update
        startTransition(() => {
            setResults(filterLargeList(e.target.value)); // Can be interrupted
        });
    };
    
    return (
        <>
            <input value={query} onChange={handleChange} />
            {isPending ? <Spinner /> : <ResultList results={results} />}
        </>
    );
}
```

---

## 8. Custom Hooks — Build Your Own

### Pattern: Extract reusable logic

```jsx
// useToggle
function useToggle(initial = false) {
    const [value, setValue] = useState(initial);
    const toggle = useCallback(() => setValue(v => !v), []);
    return [value, toggle];
}

// useFetch
function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);
    
    useEffect(() => {
        let cancelled = false;
        setLoading(true);
        
        fetch(url)
            .then(res => res.json())
            .then(data => { if (!cancelled) setData(data); })
            .catch(err => { if (!cancelled) setError(err); })
            .finally(() => { if (!cancelled) setLoading(false); });
        
        return () => { cancelled = true; };
    }, [url]);
    
    return { data, loading, error };
}

// useLocalStorage
function useLocalStorage(key, initialValue) {
    const [value, setValue] = useState(() => {
        try {
            const stored = localStorage.getItem(key);
            return stored ? JSON.parse(stored) : initialValue;
        } catch {
            return initialValue;
        }
    });
    
    useEffect(() => {
        localStorage.setItem(key, JSON.stringify(value));
    }, [key, value]);
    
    return [value, setValue];
}

// useDebounce
function useDebounce(value, delay) {
    const [debounced, setDebounced] = useState(value);
    
    useEffect(() => {
        const timer = setTimeout(() => setDebounced(value), delay);
        return () => clearTimeout(timer);
    }, [value, delay]);
    
    return debounced;
}

// useOnClickOutside
function useOnClickOutside(ref, handler) {
    useEffect(() => {
        const listener = (e) => {
            if (!ref.current || ref.current.contains(e.target)) return;
            handler(e);
        };
        document.addEventListener("mousedown", listener);
        return () => document.removeEventListener("mousedown", listener);
    }, [ref, handler]);
}

// useWindowSize
function useWindowSize() {
    const [size, setSize] = useState({
        width: window.innerWidth,
        height: window.innerHeight,
    });
    
    useEffect(() => {
        const handler = () => setSize({
            width: window.innerWidth,
            height: window.innerHeight,
        });
        window.addEventListener("resize", handler);
        return () => window.removeEventListener("resize", handler);
    }, []);
    
    return size;
}
```

---

## 🔨 TYPE-IT Drills

### Drill 1: Write `useFetch` custom hook from scratch
<details><summary>Answer</summary>

```jsx
function useFetch(url) {
    const [data, setData] = useState(null);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);
    
    useEffect(() => {
        let cancelled = false;
        setLoading(true);
        fetch(url)
            .then(res => res.json())
            .then(d => { if (!cancelled) setData(d); })
            .catch(e => { if (!cancelled) setError(e); })
            .finally(() => { if (!cancelled) setLoading(false); });
        return () => { cancelled = true; };
    }, [url]);
    
    return { data, loading, error };
}
```
</details>

### Drill 2: Write `useDebounce` custom hook
<details><summary>Answer</summary>

```jsx
function useDebounce(value, delay) {
    const [debounced, setDebounced] = useState(value);
    useEffect(() => {
        const timer = setTimeout(() => setDebounced(value), delay);
        return () => clearTimeout(timer);
    }, [value, delay]);
    return debounced;
}
```
</details>

### Drill 3: useReducer - todo list with ADD, TOGGLE, DELETE
<details><summary>Answer</summary>

```jsx
function reducer(state, action) {
    switch (action.type) {
        case "ADD":
            return [...state, { id: Date.now(), text: action.payload, done: false }];
        case "TOGGLE":
            return state.map(t =>
                t.id === action.payload ? { ...t, done: !t.done } : t
            );
        case "DELETE":
            return state.filter(t => t.id !== action.payload);
        default:
            throw new Error(`Unknown: ${action.type}`);
    }
}

function TodoApp() {
    const [todos, dispatch] = useReducer(reducer, []);
    const [text, setText] = useState("");
    
    const handleAdd = () => {
        if (text.trim()) {
            dispatch({ type: "ADD", payload: text });
            setText("");
        }
    };
    
    return (
        <div>
            <input value={text} onChange={e => setText(e.target.value)} />
            <button onClick={handleAdd}>Add</button>
            <ul>
                {todos.map(t => (
                    <li key={t.id} style={{ textDecoration: t.done ? "line-through" : "none" }}>
                        <span onClick={() => dispatch({ type: "TOGGLE", payload: t.id })}>{t.text}</span>
                        <button onClick={() => dispatch({ type: "DELETE", payload: t.id })}>×</button>
                    </li>
                ))}
            </ul>
        </div>
    );
}
```
</details>

---

#react #hooks #placement-arsenal
