# ❓ React Interview Questions — Top 40+

> [!danger] **These are the ACTUAL questions asked. Practice explaining them OUT LOUD, not just reading.**

---

## 🟢 Fundamentals (Warm-up)

### Q1. What is React? How is it different from a framework?
<details><summary>Answer</summary>

React is a **JavaScript library** for building UIs. Unlike Angular (full framework with routing, HTTP, forms built-in), React only handles the **view layer**. You pick your own router, state management, etc. This gives flexibility but requires more decisions.

Key features: Declarative, Component-based, Virtual DOM, Unidirectional data flow.
</details>

### Q2. What is JSX?
<details><summary>Answer</summary>

JSX is **syntactic sugar** for `React.createElement()`. It looks like HTML but compiles to JavaScript objects (React elements). JSX lets you write UI structure declaratively inside JavaScript. Requires a transpiler like Babel.

```jsx
<h1 className="title">Hello</h1>
// becomes
React.createElement("h1", { className: "title" }, "Hello")
```
</details>

### Q3. What is the Virtual DOM? How does it work?
<details><summary>Answer</summary>

Virtual DOM is a **lightweight JS object** representation of the real DOM. When state changes:
1. React creates a new Virtual DOM tree
2. **Diffs** it with the previous tree (reconciliation)
3. Calculates **minimum changes** needed
4. **Batches** and applies those changes to the real DOM

This is faster than directly manipulating the DOM because reading/writing the DOM is expensive.
</details>

### Q4. What are keys and why are they important?
<details><summary>Answer</summary>

Keys help React **identify which items changed, moved, or were deleted** in lists. Without keys, React uses index (bad for reordering). With stable unique keys, React can efficiently reuse DOM elements instead of recreating them.

Rules: Use **unique IDs** (not array index). Must be stable — don't generate random keys.
</details>

### Q5. Controlled vs Uncontrolled components?
<details><summary>Answer</summary>

**Controlled**: React state is the "single source of truth". Form value is set by state, changes go through `onChange` → `setState`.

**Uncontrolled**: DOM manages the state. Use `ref` to read values. Good for file inputs or integrating with non-React code.

Use controlled for most cases — better validation, conditional disabling, etc.
</details>

---

## 🟡 Hooks & State

### Q6. Explain the `useEffect` cleanup function. When does it run?
<details><summary>Answer</summary>

The cleanup function runs:
1. **Before** the effect runs again (if deps changed)
2. When the component **unmounts**

Use cases: Clearing intervals/timeouts, removing event listeners, cancelling API requests, unsubscribing from websockets.

```jsx
useEffect(() => {
    const sub = subscribe(id);
    return () => sub.unsubscribe(); // cleanup
}, [id]); // runs cleanup + new effect whenever id changes
```
</details>

### Q7. Why can't you call hooks inside conditions or loops?
<details><summary>Answer</summary>

React relies on the **order** of hook calls to associate state with the correct `useState`/`useEffect`. Hooks are stored in a **linked list**. If you skip a hook call (conditional), the order breaks and hooks map to wrong state.

That's why hooks must be at the **top level** of the component function — same order every render.
</details>

### Q8. `useState` vs `useReducer` — when to use which?
<details><summary>Answer</summary>

- **useState**: Simple state (boolean, number, string), independent values
- **useReducer**: Complex state with multiple sub-values, when next state depends on previous, when state transitions have clear "actions" (like a form with many fields)

Rule of thumb: If you have 3+ related `useState` calls, consider `useReducer`.
</details>

### Q9. What's the difference between `useMemo` and `useCallback`?
<details><summary>Answer</summary>

- `useMemo(() => value, [deps])` — memoizes a **computed value**
- `useCallback(() => fn, [deps])` — memoizes a **function reference**

`useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`.

Use `useMemo` for expensive computations. Use `useCallback` to stabilize function props passed to `React.memo` children.
</details>

### Q10. Explain `useRef`. When would you use it?
<details><summary>Answer</summary>

`useRef` creates a **persistent mutable container** (`.current`) that doesn't cause re-renders when changed.

Use cases:
1. DOM element access (focus, scroll, measure)
2. Store previous values
3. Store mutable values like timer IDs
4. Keep reference to latest value in closures
</details>

### Q11. What is state batching in React 18?
<details><summary>Answer</summary>

React 18 **automatically batches** all state updates into a single re-render, even inside promises, timeouts, and native event handlers. In React 17, batching only worked inside React event handlers.

```jsx
// React 18: ONE re-render
setTimeout(() => {
    setCount(1);
    setFlag(true);
    // Single re-render
}, 0);
```

Use `flushSync` to force immediate re-render if needed (rare).
</details>

---

## 🔴 Advanced Concepts

### Q12. What is React Fiber?
<details><summary>Answer</summary>

Fiber is React's **reconciliation engine** (React 16+). It reimplements the stack-based reconciler with an **incremental rendering** algorithm.

Key abilities:
- **Pause** work and come back later
- **Prioritize** different types of updates
- **Abort** work that's no longer needed
- **Reuse** previously completed work

This enables features like Suspense, concurrent rendering, and transitions.
</details>

### Q13. Explain Context API re-rendering behavior
<details><summary>Answer</summary>

When a Context Provider's `value` changes, **ALL consumers re-render**, even if they only use a part of the value.

Solutions:
1. Split into multiple smaller contexts
2. Memoize the value: `useMemo(() => ({ theme, toggle }), [theme])`
3. Use state management libs (Zustand, Redux) for frequently changing values
4. Use `React.memo` on intermediate components
</details>

### Q14. How does React.memo work? Shallow comparison pitfalls?
<details><summary>Answer</summary>

`React.memo` wraps a component and **skips re-rendering** if props haven't changed (shallow comparison by default).

Pitfalls:
- Objects/arrays create **new references** each render → always "different"
- Functions create new references → always "different"
- Fix: `useMemo` for objects, `useCallback` for functions
- Custom comparator: `React.memo(Comp, (prev, next) => prev.id === next.id)`
</details>

### Q15. What are Higher-Order Components? Give an example.
<details><summary>Answer</summary>

A HOC is a **function** that takes a component and returns a new enhanced component. It's a pattern for reusing component logic.

```jsx
function withAuth(WrappedComponent) {
    return function(props) {
        const { user } = useAuth();
        if (!user) return <Redirect to="/login" />;
        return <WrappedComponent {...props} user={user} />;
    };
}
const ProtectedDashboard = withAuth(Dashboard);
```

Modern alternative: Custom hooks. HOCs can cause "wrapper hell" and prop name collisions.
</details>

### Q16. What is the difference between `useEffect` and `useLayoutEffect`?
<details><summary>Answer</summary>

| | useEffect | useLayoutEffect |
|---|---|---|
| When | After paint (async) | After DOM mutation, before paint (sync) |
| Blocks paint? | No | Yes |
| Use case | API calls, subscriptions | DOM measurements, prevent visual flicker |

Use `useLayoutEffect` when you need to measure DOM elements and update state based on measurements before the user sees the initial render.
</details>

### Q17. What are Error Boundaries?
<details><summary>Answer</summary>

Class components that catch JavaScript errors in their **child component tree** during rendering, lifecycle methods, and constructors.

They DON'T catch: event handlers, async code, SSR, errors in the boundary itself.

Must use `getDerivedStateFromError` (to show fallback) and `componentDidCatch` (for logging). No hooks equivalent yet.
</details>

### Q18. Explain React's reconciliation algorithm
<details><summary>Answer</summary>

Two heuristics make it O(n):
1. **Different types = different trees**: `<div>` → `<span>` = destroy old, create new
2. **Keys identify children**: Stable keys let React match items across renders

Process:
- Same type → update props, recurse children
- Different type → unmount old tree, mount new tree
- Lists → use keys to match, reorder DOM nodes instead of recreating
</details>

---

## 🟣 Tricky / Scenario Questions

### Q19. Can you update state directly? What happens?
<details><summary>Answer</summary>

No. Directly mutating state (`state.count = 5`) **won't trigger a re-render**. React compares references — if the reference is the same, it assumes nothing changed.

Always use `setState`/`setX` which creates a new reference and schedules a re-render.
</details>

### Q20. Why shouldn't you use `index` as a key?
<details><summary>Answer</summary>

When items are **reordered, inserted, or deleted**, indices shift. React associates state with the key — if key doesn't change, React reuses the component state. This causes:
- Input values appearing in wrong items
- Animations firing incorrectly
- Stale state in child components

OK to use index when: List is static, never reordered, no IDs available.
</details>

### Q21. Explain the `useEffect` dependency array edge case with closures
<details><summary>Answer</summary>

```jsx
const [count, setCount] = useState(0);

useEffect(() => {
    const id = setInterval(() => {
        console.log(count); // Always 0! Stale closure
    }, 1000);
    return () => clearInterval(id);
}, []); // Empty deps = captures initial count
```

Fix: Use functional update `setCount(c => c + 1)` or add `count` to deps.
</details>

### Q22. How would you optimize a list of 10,000 items?
<details><summary>Answer</summary>

1. **Virtualization** (react-window / react-virtuoso) — only render visible items
2. `React.memo` on list items
3. `useMemo` for filtering/sorting
4. Pagination or infinite scroll
5. `useTransition` for search filtering (React 18)
</details>

### Q23. Explain prop drilling and solutions
<details><summary>Answer</summary>

Prop drilling = passing props through many intermediate components that don't use them.

Solutions (in order of complexity):
1. **Component composition** — pass components as children/props
2. **Context API** — for infrequently changing data (theme, auth)
3. **State management library** (Zustand, Redux) — for complex/frequent updates
</details>

### Q24. What happens when you call `setState` in `render`?
<details><summary>Answer</summary>

**Infinite loop!** `setState` → re-render → `setState` → re-render → ...

React will throw: "Too many re-renders". Never update state unconditionally during render. If you need derived state, just compute it as a variable during render.
</details>

### Q25. SSR vs CSR — when would you use each?
<details><summary>Answer</summary>

**CSR (Client-Side Rendering)**: Browser downloads empty HTML + JS bundle, JS renders the page. Good for: dashboards, admin panels, SPAs.

**SSR (Server-Side Rendering)**: Server generates full HTML, sends to client. Good for: SEO, first paint speed, public pages.

**SSG (Static Site Generation)**: HTML generated at build time. Good for: blogs, docs, marketing pages.

Next.js supports all three.
</details>

---

## 💎 Code-Based Questions

### Q26. What's the output?
```jsx
function App() {
    const [count, setCount] = useState(0);
    
    const handleClick = () => {
        setCount(count + 1);
        setCount(count + 1);
        setCount(count + 1);
    };
    
    return <button onClick={handleClick}>{count}</button>;
}
// After one click, count = ?
```
<details><summary>Answer</summary>

**count = 1** (not 3). All three `setCount(count + 1)` use the same stale `count` (0), so all set to 1.

Fix: Use functional update `setCount(c => c + 1)` — then each reads the latest value. Result: 3.
</details>

### Q27. What's the output?
```jsx
function App() {
    const [count, setCount] = useState(0);
    
    useEffect(() => {
        console.log("Effect:", count);
        return () => console.log("Cleanup:", count);
    }, [count]);
    
    // User clicks button twice (count: 0 → 1 → 2)
}
```
<details><summary>Answer</summary>

```
Effect: 0           // mount
Cleanup: 0          // before effect re-runs
Effect: 1           // count changed to 1
Cleanup: 1          // before effect re-runs
Effect: 2           // count changed to 2
```
Cleanup runs with the **previous** value before the new effect runs with the new value.
</details>

### Q28. Fix this infinite loop
```jsx
function UserProfile({ userId }) {
    const [user, setUser] = useState(null);
    
    useEffect(() => {
        fetch(`/api/users/${userId}`)
            .then(res => res.json())
            .then(data => setUser(data));
    }); // Missing dependency array!
    
    return <div>{user?.name}</div>;
}
```
<details><summary>Answer</summary>

Add `[userId]` as dependency array. Without it, effect runs every render. `setUser` causes re-render → effect runs again → infinite loop.

```jsx
useEffect(() => {
    fetch(`/api/users/${userId}`)
        .then(res => res.json())
        .then(data => setUser(data));
}, [userId]); // ✅ Only re-fetch when userId changes
```
</details>

---

## 🎯 Quick-Fire Round (One-liner answers)

| Question | Answer |
|----------|--------|
| React vs ReactDOM? | React = core library (createElement, components), ReactDOM = rendering to DOM |
| `Fragment` purpose? | Group children without adding extra DOM node |
| `StrictMode` does what? | Double-invokes lifecycle/effects in dev to find bugs |
| `forwardRef` purpose? | Pass ref through component to a child DOM element |
| `useImperativeHandle`? | Customize the ref value exposed to parent |
| `dangerouslySetInnerHTML`? | Render raw HTML (XSS risk — sanitize!) |
| Portals? | Render children into a DOM node outside parent hierarchy (modals) |
| `flushSync`? | Force synchronous state update + DOM paint |
| Server Components? | Components that run on server, zero JS sent to client (Next.js 13+) |

---

## Score Tracker

| Section | Questions | Got Right | Score |
|---------|-----------|-----------|-------|
| Fundamentals | 5 | __ / 5 | |
| Hooks & State | 6 | __ / 6 | |
| Advanced | 7 | __ / 7 | |
| Tricky | 7 | __ / 7 | |
| Code-Based | 3 | __ / 3 | |
| Quick-Fire | 9 | __ / 9 | |
| **Total** | **37** | **__ / 37** | |

> [!important] **Target: 30+ / 37 on first attempt. Practice any you missed twice.**

---

#react #interview-questions #placement-arsenal
