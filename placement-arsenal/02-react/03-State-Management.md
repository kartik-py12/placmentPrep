# 🗃️ State Management — When & What to Use

> [!tip] **Know the tradeoffs. Interviewers love asking "When would you use X over Y?"**

---

## Decision Flowchart

```mermaid
flowchart TD
    A["Need to share state?"] -->|"No — local only"| B["useState / useReducer"]
    A -->|"Yes"| C{"How many<br/>components need it?"}
    C -->|"2-3 (parent-child)"| D["Lift state up + props"]
    C -->|"Many, but rarely changes"| E["Context API"]
    C -->|"Many, changes often"| F{"App complexity?"}
    F -->|"Medium"| G["Zustand"]
    F -->|"Large / Enterprise"| H["Redux Toolkit"]
    
    style B fill:#22c55e,color:#000
    style D fill:#22c55e,color:#000
    style E fill:#3b82f6,color:#fff
    style G fill:#7c3aed,color:#fff
    style H fill:#dc2626,color:#fff
```

---

## 1. Lifting State Up

The simplest pattern. Child tells parent, parent updates state.

```jsx
function Parent() {
    const [selected, setSelected] = useState(null);
    
    return (
        <div>
            <ChildA onSelect={setSelected} />
            <ChildB selected={selected} />
        </div>
    );
}
```

---

## 2. Context API (Built-in React)

### Full Pattern: Theme Context

```jsx
// 1. Create context + provider
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext();

export function ThemeProvider({ children }) {
    const [theme, setTheme] = useState("light");
    const toggle = () => setTheme(t => t === "light" ? "dark" : "light");
    
    return (
        <ThemeContext.Provider value={{ theme, toggle }}>
            {children}
        </ThemeContext.Provider>
    );
}

// 2. Custom hook (cleaner than useContext everywhere)
export function useTheme() {
    const context = useContext(ThemeContext);
    if (!context) throw new Error("useTheme must be used within ThemeProvider");
    return context;
}

// 3. Usage
function App() {
    return (
        <ThemeProvider>
            <Navbar />
            <Main />
        </ThemeProvider>
    );
}

function Navbar() {
    const { theme, toggle } = useTheme();
    return <button onClick={toggle}>Current: {theme}</button>;
}
```

### Auth Context (Interview Classic)

```jsx
const AuthContext = createContext();

function AuthProvider({ children }) {
    const [user, setUser] = useState(null);
    
    const login = async (email, password) => {
        const res = await fetch("/api/login", {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({ email, password }),
        });
        const data = await res.json();
        setUser(data.user);
        localStorage.setItem("token", data.token);
    };
    
    const logout = () => {
        setUser(null);
        localStorage.removeItem("token");
    };
    
    return (
        <AuthContext.Provider value={{ user, login, logout, isAuthenticated: !!user }}>
            {children}
        </AuthContext.Provider>
    );
}

const useAuth = () => useContext(AuthContext);
```

### Context Limitations

> [!warning] **Context causes ALL consumers to re-render when the provider value changes.** Even if a consumer only uses `theme` and you updated `setUser` in the same context.

**Fix: Split contexts by update frequency**
```jsx
// ❌ One fat context
<AppContext.Provider value={{ user, theme, cart, notifications }}>

// ✅ Split
<AuthProvider>
    <ThemeProvider>
        <CartProvider>
            {children}
        </CartProvider>
    </ThemeProvider>
</AuthProvider>
```

---

## 3. useReducer + Context (Redux-like, no library)

```jsx
// actions.js
const ACTIONS = {
    ADD_TODO: "ADD_TODO",
    TOGGLE_TODO: "TOGGLE_TODO",
    DELETE_TODO: "DELETE_TODO",
};

// reducer.js
function todoReducer(state, action) {
    switch (action.type) {
        case ACTIONS.ADD_TODO:
            return [...state, { id: Date.now(), text: action.payload, done: false }];
        case ACTIONS.TOGGLE_TODO:
            return state.map(t => t.id === action.payload ? { ...t, done: !t.done } : t);
        case ACTIONS.DELETE_TODO:
            return state.filter(t => t.id !== action.payload);
        default:
            return state;
    }
}

// TodoContext.js
const TodoContext = createContext();

function TodoProvider({ children }) {
    const [todos, dispatch] = useReducer(todoReducer, []);
    return (
        <TodoContext.Provider value={{ todos, dispatch }}>
            {children}
        </TodoContext.Provider>
    );
}

const useTodos = () => useContext(TodoContext);
```

---

## 4. Redux Toolkit (RTK) — The Industry Standard

### Setup

```bash
npm install @reduxjs/toolkit react-redux
```

### Slice (Reducer + Actions in one)

```jsx
// features/counterSlice.js
import { createSlice } from "@reduxjs/toolkit";

const counterSlice = createSlice({
    name: "counter",
    initialState: { value: 0 },
    reducers: {
        increment: (state) => { state.value += 1; },       // Immer handles immutability!
        decrement: (state) => { state.value -= 1; },
        incrementByAmount: (state, action) => {
            state.value += action.payload;
        },
        reset: () => ({ value: 0 }),
    },
});

export const { increment, decrement, incrementByAmount, reset } = counterSlice.actions;
export default counterSlice.reducer;
```

### Store

```jsx
// app/store.js
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "../features/counterSlice";
import todosReducer from "../features/todosSlice";

export const store = configureStore({
    reducer: {
        counter: counterReducer,
        todos: todosReducer,
    },
});
```

### Provider + Usage

```jsx
// index.js
import { Provider } from "react-redux";
import { store } from "./app/store";

root.render(
    <Provider store={store}>
        <App />
    </Provider>
);

// Component
import { useSelector, useDispatch } from "react-redux";
import { increment, decrement } from "./features/counterSlice";

function Counter() {
    const count = useSelector(state => state.counter.value);
    const dispatch = useDispatch();
    
    return (
        <div>
            <p>{count}</p>
            <button onClick={() => dispatch(increment())}>+</button>
            <button onClick={() => dispatch(decrement())}>-</button>
        </div>
    );
}
```

### Async with createAsyncThunk

```jsx
import { createSlice, createAsyncThunk } from "@reduxjs/toolkit";

export const fetchUsers = createAsyncThunk("users/fetch", async () => {
    const res = await fetch("/api/users");
    return res.json();
});

const usersSlice = createSlice({
    name: "users",
    initialState: { data: [], loading: false, error: null },
    reducers: {},
    extraReducers: (builder) => {
        builder
            .addCase(fetchUsers.pending, (state) => {
                state.loading = true;
                state.error = null;
            })
            .addCase(fetchUsers.fulfilled, (state, action) => {
                state.loading = false;
                state.data = action.payload;
            })
            .addCase(fetchUsers.rejected, (state, action) => {
                state.loading = false;
                state.error = action.error.message;
            });
    },
});
```

---

## 5. Zustand (Simple & Modern)

```bash
npm install zustand
```

```jsx
import { create } from "zustand";

// Create store (no boilerplate!)
const useStore = create((set, get) => ({
    count: 0,
    todos: [],
    
    increment: () => set(state => ({ count: state.count + 1 })),
    decrement: () => set(state => ({ count: state.count - 1 })),
    
    addTodo: (text) => set(state => ({
        todos: [...state.todos, { id: Date.now(), text, done: false }]
    })),
    
    toggleTodo: (id) => set(state => ({
        todos: state.todos.map(t => t.id === id ? { ...t, done: !t.done } : t)
    })),
    
    // Computed values
    get completedCount() {
        return get().todos.filter(t => t.done).length;
    },
}));

// Use in component (auto re-renders on change)
function Counter() {
    const count = useStore(state => state.count);
    const increment = useStore(state => state.increment);
    return <button onClick={increment}>{count}</button>;
}

// Selective subscription (only re-render when specific value changes)
function TodoCount() {
    const todoCount = useStore(state => state.todos.length);
    return <span>{todoCount} todos</span>;
}
```

---

## Comparison Table

| Feature | Context | useReducer+Context | Redux Toolkit | Zustand |
|---------|---------|-------------------|---------------|---------|
| Setup | None | None | ~5 files | 1 file |
| Boilerplate | Low | Medium | Medium | Very Low |
| DevTools | No | No | Yes | Yes (middleware) |
| Async | Manual | Manual | createAsyncThunk | Built-in |
| Performance | ⚠️ Re-renders all | ⚠️ Re-renders all | ✅ Selective | ✅ Selective |
| Best for | Theme, Auth | Medium apps | Large apps | Any size |
| Learning curve | Easy | Easy | Medium | Easy |

---

## 🔨 TYPE-IT Drill

### Drill: Create a full Context + Provider + Custom Hook for Cart
<details><summary>Answer</summary>

```jsx
const CartContext = createContext();

function CartProvider({ children }) {
    const [cart, dispatch] = useReducer(cartReducer, []);
    
    const addItem = (item) => dispatch({ type: "ADD", payload: item });
    const removeItem = (id) => dispatch({ type: "REMOVE", payload: id });
    const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
    
    return (
        <CartContext.Provider value={{ cart, addItem, removeItem, total }}>
            {children}
        </CartContext.Provider>
    );
}

function cartReducer(state, action) {
    switch (action.type) {
        case "ADD":
            const existing = state.find(i => i.id === action.payload.id);
            if (existing) {
                return state.map(i => i.id === action.payload.id
                    ? { ...i, qty: i.qty + 1 }
                    : i
                );
            }
            return [...state, { ...action.payload, qty: 1 }];
        case "REMOVE":
            return state.filter(i => i.id !== action.payload);
        default:
            return state;
    }
}

const useCart = () => {
    const ctx = useContext(CartContext);
    if (!ctx) throw new Error("useCart must be within CartProvider");
    return ctx;
};
```
</details>

---

#react #state-management #redux #zustand #placement-arsenal
