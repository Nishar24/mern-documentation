# React.js — Complete Documentation

---

# 01 — Introduction to React

## Explanation

* **React** ek JavaScript library hai.
* React ka use **User Interface (UI)** banane ke liye hota hai.
* React ko originally Facebook ne develop kiya tha.
* React me UI ko **components** me divide karke application banayi jati hai.
* React **SPA (Single Page Application)** banane me commonly use hota hai.

---

## ⭐ Interview Important

```text
React -> JavaScript library for building user interfaces.

React ke main concepts:
Components
JSX
Props
State
Hooks
Events
Conditional Rendering
Lists
Forms
Routing
API Calls
Context API
```

---

# 02 — React Project Create Karna

## Vite

```bash
npm create vite@latest my-app
```

Project folder me:

```bash
cd my-app
```

Dependencies:

```bash
npm install
```

Project run:

```bash
npm run dev
```

---

## ⭐ Interview Important

```text
Vite -> React development ke liye fast build tool.

npm install
-> Dependencies install karta hai.

npm run dev
-> Development server start karta hai.
```

---

# 03 — React Project Structure

Common structure:

```text
my-app/
│
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── package.json
├── package-lock.json
└── vite.config.js
```

---

## Important Files

### `main.jsx`

React application ko DOM me render karta hai.

### `App.jsx`

Main/root component.

### `package.json`

Project dependencies aur scripts contain karta hai.

---

# 04 — First React Component

```jsx
function App() {
  return (
    <h1>Hello React</h1>
  );
}

export default App;
```

---

## Explanation

`App` ek **functional component** hai.

---

# 05 — JSX

## Code

```jsx
function App() {
  return (
    <h1>Hello World</h1>
  );
}
```

---

## Explanation

JSX ka syntax HTML jaisa dikhta hai, lekin ye JavaScript ke andar UI likhne ka syntax hai.

---

## JavaScript inside JSX

```jsx
function App() {

  const name = "Nishar";

  return (
    <h1>Hello {name}</h1>
  );
}
```

Output:

```text
Hello Nishar
```

---

## ⭐ Interview Important

```text
JSX -> JavaScript XML

JSX me JavaScript expression ko {}
ke andar likhte hain.
```

---

# 06 — JSX Rules

## One Parent Element

❌ Incorrect:

```jsx
return (
  <h1>Hello</h1>
  <p>Welcome</p>
);
```

✅ Correct:

```jsx
return (
  <div>
    <h1>Hello</h1>
    <p>Welcome</p>
  </div>
);
```

---

## Fragment

```jsx
return (
  <>
    <h1>Hello</h1>
    <p>Welcome</p>
  </>
);
```

---

## ⭐ Interview Important

> React component generally ek single parent element return karta hai. Extra wrapper avoid karne ke liye `Fragment` `<>...</>` use kar sakte hain.

---

# 07 — Components

## Component

```jsx
function Header() {
  return <h1>My Website</h1>;
}
```

Use:

```jsx
function App() {
  return (
    <>
      <Header />
      <p>Welcome</p>
    </>
  );
}
```

---

## ⭐ Interview Important

> React application ko small reusable components me divide kiya jata hai.

---

# 08 — Component Naming

React component ka naam generally **Capital letter** se start hota hai.

```jsx
function Header() {
  return <h1>Header</h1>;
}
```

Correct:

```jsx
<Header />
```

---

# 09 — Props

## Parent Component

```jsx
function App() {
  return (
    <User
      name="Nishar"
      age={26}
    />
  );
}
```

## Child Component

```jsx
function User(props) {
  return (
    <h2>
      {props.name} - {props.age}
    </h2>
  );
}
```

---

## ⭐ Interview Important

```text
Props -> Parent se Child component ko data pass karne ke liye.

Props read-only hote hain.
Child component directly props ko modify nahi karta.
```

---

# 10 — Props Destructuring

Instead of:

```jsx
function User(props) {
  return <h2>{props.name}</h2>;
}
```

Use:

```jsx
function User({ name, age }) {
  return (
    <h2>
      {name} - {age}
    </h2>
  );
}
```

---

# 11 — Children Props

```jsx
function Card({ children }) {
  return (
    <div>
      {children}
    </div>
  );
}
```

Use:

```jsx
<Card>
  <h2>Hello</h2>
</Card>
```

---

# 12 — State

React me component ka changing data **state** ke through manage kiya jata hai.

```jsx
import { useState } from "react";

function App() {

  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
```

---

## Explanation

```text
count
-> Current state value

setCount
-> State update karne ka function

useState(0)
-> Initial value 0
```

---

## ⭐ Interview Important

> State component ke dynamic data ko store aur manage karne ke liye use hoti hai.

---

# 13 — useState()

## Syntax

```jsx
const [state, setState] = useState(initialValue);
```

Example:

```jsx
const [name, setName] = useState("Nishar");
```

Update:

```jsx
setName("Ali");
```

---

# 14 — State Update

❌ Direct mutation:

```jsx
count = count + 1;
```

✅ Correct:

```jsx
setCount(count + 1);
```

---

# 15 — Event Handling

## onClick

```jsx
function App() {

  function handleClick() {
    alert("Button clicked");
  }

  return (
    <button onClick={handleClick}>
      Click Me
    </button>
  );
}
```

---

## Common Events

```text
onClick
onChange
onSubmit
onMouseEnter
onMouseLeave
onKeyDown
onKeyUp
```

---

# 16 — Event Object

```jsx
function App() {

  function handleChange(event) {
    console.log(event.target.value);
  }

  return (
    <input onChange={handleChange} />
  );
}
```

---

## ⭐ Interview Important

```text
event.target.value
-> Input ki current value.

event.target
-> Event trigger karne wala element.
```

---

# 17 — Conditional Rendering

## if

```jsx
function App() {

  const isLoggedIn = true;

  if (isLoggedIn) {
    return <h1>Welcome</h1>;
  }

  return <h1>Please Login</h1>;
}
```

---

# 18 — Ternary Operator

```jsx
const isLoggedIn = true;

return (
  <>
    {isLoggedIn
      ? <h1>Welcome</h1>
      : <h1>Please Login</h1>
    }
  </>
);
```

---

## ⭐ Interview Important

```text
condition ? trueResult : falseResult
```

---

# 19 — Logical AND Rendering

```jsx
const isAdmin = true;

return (
  <>
    {isAdmin && <button>Admin Panel</button>}
  </>
);
```

---

# 20 — Rendering Lists

```jsx
const users = [
  "Ali",
  "Aman",
  "Rahul"
];

function App() {
  return (
    <ul>
      {users.map((user) => (
        <li key={user}>
          {user}
        </li>
      ))}
    </ul>
  );
}
```

---

## ⭐ Interview Important

> React me arrays ko UI me display karne ke liye commonly `.map()` use hota hai.

---

# 21 — key Prop

```jsx
users.map((user) => (
  <li key={user}>
    {user}
  </li>
))
```

---

## Explanation

`key` React ko list items ko efficiently identify/update karne me help karta hai.

---

## ⭐ Interview Important

> `key` unique aur stable honi chahiye.

---

# 22 — Forms

```jsx
function App() {

  const [name, setName] = useState("");

  return (
    <form>
      <input
        value={name}
        onChange={(e) =>
          setName(e.target.value)
        }
      />

      <button type="submit">
        Submit
      </button>
    </form>
  );
}
```

---

# 23 — Controlled Component

Jab input ki value React state se control hoti hai, usse **controlled component** kehte hain.

```jsx
const [email, setEmail] = useState("");

<input
  value={email}
  onChange={(e) =>
    setEmail(e.target.value)
  }
/>
```

---

## ⭐ Interview Important

```text
Controlled Input
-> Input value React state ke through controlled hoti hai.
```

---

# 24 — Form Submit

```jsx
function App() {

  function handleSubmit(e) {
    e.preventDefault();

    console.log("Form submitted");
  }

  return (
    <form onSubmit={handleSubmit}>

      <input />

      <button type="submit">
        Submit
      </button>

    </form>
  );
}
```

---

## ⭐ Interview Important

```text
e.preventDefault()
-> Browser ka default form submission behavior prevent karta hai.
```

---

# 25 — useEffect()

```jsx
import { useEffect } from "react";

useEffect(() => {
  console.log("Component rendered");
}, []);
```

---

## Explanation

`useEffect` side effects perform karne ke liye use hota hai.

Examples:

```text
API calls
Event listeners
Timers
Subscriptions
External systems ke saath synchronization
```

---

# 26 — useEffect Dependency Array

## Empty Array

```jsx
useEffect(() => {
  console.log("Runs after initial mount");
}, []);
```

---

## Dependency

```jsx
useEffect(() => {
  console.log("Count changed");
}, [count]);
```

---

## No Dependency Array

```jsx
useEffect(() => {
  console.log("Runs after renders");
});
```

---

## ⭐ Interview Important

```text
[]       -> Initial mount ke baad effect.
[count]  -> count change hone par effect.
No array -> Every render ke baad effect.
```

---

# 27 — useRef()

```jsx
import { useRef } from "react";

function App() {

  const inputRef = useRef(null);

  function focusInput() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />

      <button onClick={focusInput}>
        Focus
      </button>
    </>
  );
}
```

---

## ⭐ Interview Important

> `useRef` DOM element ko reference karne aur aisi mutable value rakhne ke liye useful hai jiske change se re-render zaroori nahi hota.

---

# 28 — useMemo()

```jsx
import { useMemo } from "react";

const result = useMemo(() => {
  return expensiveCalculation(data);
}, [data]);
```

---

## Explanation

Expensive calculation ka result memoize karne ke liye use hota hai.

---

# 29 — useCallback()

```jsx
import { useCallback } from "react";

const handleClick = useCallback(() => {
  console.log("Clicked");
}, []);
```

---

## Explanation

Function reference ko memoize karne ke liye use hota hai.

---

## ⭐ Interview Important

```text
useMemo
-> Calculated value memoize.

useCallback
-> Function reference memoize.
```

---

# 30 — Context API

Context ka use deeply nested components me data share karne ke liye kiya ja sakta hai.

```jsx
import {
  createContext,
  useContext
} from "react";

const UserContext = createContext();
```

Provider:

```jsx
<UserContext.Provider value={user}>
  <App />
</UserContext.Provider>
```

Consume:

```jsx
const user = useContext(UserContext);
```

---

## ⭐ Interview Important

> Context API prop drilling ko reduce karne ke liye useful hai.

---

# 31 — Prop Drilling

Agar data:

```text
Parent
  ↓
Child
  ↓
GrandChild
  ↓
Component
```

multiple levels se pass karna pade, to ise **prop drilling** kaha jata hai.

Context API is problem ko reduce kar sakti hai.

---

# 32 — Custom Hooks

Custom Hook reusable logic ko share karne ke liye banaya jata hai.

```jsx
function useCounter() {

  const [count, setCount] =
    useState(0);

  return {
    count,
    increment: () =>
      setCount(count + 1)
  };
}
```

---

## ⭐ Interview Important

> Custom hooks ka naam generally `use` se start hota hai.

---

# 33 — React Router

Install:

```bash
npm install react-router-dom
```

Example:

```jsx
import {
  BrowserRouter,
  Routes,
  Route
} from "react-router-dom";
```

```jsx
<BrowserRouter>

  <Routes>

    <Route
      path="/"
      element={<Home />}
    />

    <Route
      path="/about"
      element={<About />}
    />

  </Routes>

</BrowserRouter>
```

---

## ⭐ Interview Important

> React Router React application me client-side routing ke liye use hota hai.

---

# 34 — Link

```jsx
import { Link } from "react-router-dom";

<Link to="/about">
  About
</Link>
```

---

## Explanation

`Link` page ko full reload kiye bina route navigate karne ke liye use hota hai.

---

# 35 — useNavigate()

```jsx
import { useNavigate } from "react-router-dom";

const navigate = useNavigate();

navigate("/about");
```

---

# 36 — API Call using fetch()

```jsx
useEffect(() => {

  fetch("https://api.example.com/users")
    .then((response) =>
      response.json()
    )
    .then((data) => {
      console.log(data);
    });

}, []);
```

---

# 37 — API Call using async/await

```jsx
useEffect(() => {

  async function getUsers() {

    const response =
      await fetch(
        "https://api.example.com/users"
      );

    const data =
      await response.json();

    console.log(data);
  }

  getUsers();

}, []);
```

---

# 38 — Axios

Install:

```bash
npm install axios
```

Use:

```jsx
import axios from "axios";

const response =
  await axios.get(
    "https://api.example.com/users"
  );

console.log(response.data);
```

---

## ⭐ Interview Important

```text
fetch()
-> Browser ka built-in API.

axios
-> HTTP client library.
```

---

# 39 — Loading State

```jsx
const [loading, setLoading] =
  useState(true);
```

API ke time:

```jsx
setLoading(true);
```

Complete hone ke baad:

```jsx
setLoading(false);
```

UI:

```jsx
{loading && <p>Loading...</p>}
```

---

# 40 — Error State

```jsx
const [error, setError] =
  useState(null);
```

```jsx
try {

  // API call

} catch (err) {

  setError(
    "Something went wrong"
  );

}
```

---

# 41 — React Component Lifecycle

Common lifecycle phases:

```text
Mount
Update
Unmount
```

`useEffect` in phases ke saath side effects manage karne me commonly use hota hai.

---

# 42 — React.memo()

```jsx
import React from "react";

const User = React.memo(
  function User({ name }) {

    return <h2>{name}</h2>;

  }
);
```

---

## Explanation

Props same hone par unnecessary re-render ko reduce karne me help kar sakta hai.

---

# 43 — State Lifting

Agar do sibling components ko same data chahiye, state ko unke common parent me move kiya ja sakta hai.

```text
        Parent
       /      \
   Child A   Child B
```

State:

```text
Parent
  ↓
Child A
Child B
```

---

## ⭐ Interview Important

> State ko common parent me move karna **Lifting State Up** kehlata hai.

---

# 44 — React Virtual DOM

React UI representation ka in-memory model maintain karta hai aur changes ko efficiently commit karta hai.

---

## ⭐ Interview Important

> React rendering ko efficient banane ke liye reconciliation process use karta hai.

---

# 45 — React Reconciliation

Jab state ya props change hote hain, React determine karta hai ki UI me kya changes required hain.

Is process ko **reconciliation** kaha jata hai.

---

# 46 — React vs JavaScript

| JavaScript                             | React                        |
| -------------------------------------- | ---------------------------- |
| Programming language                   | JavaScript library           |
| General purpose                        | UI development               |
| DOM manually manipulate kar sakte hain | Declarative UI approach      |
| No component system by default         | Component-based architecture |

---

# 47 — React vs Angular

| React                                | Angular                |
| ------------------------------------ | ---------------------- |
| Library                              | Framework              |
| JavaScript/JSX                       | TypeScript             |
| Flexible                             | More opinionated       |
| Ecosystem se tools choose karte hain | Many features built-in |

---

# 48 — React Important Hooks

| Hook            | Use                     |
| --------------- | ----------------------- |
| `useState()`    | State manage            |
| `useEffect()`   | Side effects            |
| `useContext()`  | Context data            |
| `useRef()`      | Reference/mutable value |
| `useMemo()`     | Value memoization       |
| `useCallback()` | Function memoization    |
| Custom Hook     | Reusable logic          |

---

# 49 — ⭐ React Interview Questions

### Q1. React kya hai?

**Answer:**
React JavaScript ki library hai jo user interfaces build karne ke liye use hoti hai.

---

### Q2. JSX kya hai?

**Answer:**
JSX JavaScript ke andar HTML-like syntax likhne ka syntax hai.

---

### Q3. Component kya hota hai?

**Answer:**
Component UI ka reusable independent part hota hai.

---

### Q4. Props kya hote hain?

**Answer:**
Props parent component se child component ko data pass karne ke liye use hote hain.

---

### Q5. State kya hoti hai?

**Answer:**
State component ka dynamic data manage karti hai.

---

### Q6. Props aur State me difference?

```text
Props
-> Parent se Child
-> Read-only

State
-> Component ka internal/dynamic data
-> State setter se update
```

---

### Q7. useState kya karta hai?

**Answer:**
Functional component me state add/manage karne ke liye `useState()` hook use hota hai.

---

### Q8. useEffect kya karta hai?

**Answer:**
Side effects ko synchronize/manage karne ke liye useEffect use hota hai.

---

### Q9. Prop Drilling kya hai?

**Answer:**
Data ko multiple intermediate components ke through deeply nested component tak props ke form me pass karna prop drilling hai.

---

### Q10. Context API kya hai?

**Answer:**
Context API component tree me data share karne ka mechanism hai, jo prop drilling ko reduce kar sakta hai.

---

### Q11. Controlled component kya hai?

**Answer:**
Jab form input ki value React state se controlled hoti hai, use controlled component kehte hain.

---

### Q12. `key` prop kyu use hota hai?

**Answer:**
List ke elements ko uniquely identify karne aur reconciliation me React ki help karne ke liye.

---

### Q13. `useMemo` aur `useCallback` me difference?

```text
useMemo
-> Value memoize karta hai.

useCallback
-> Function reference memoize karta hai.
```

---

### Q14. `useRef` ka use?

**Answer:**
DOM references aur aisi mutable values ke liye jo change hone par necessarily re-render trigger nahi karti.

---

### Q15. State lifting kya hai?

**Answer:**
Shared state ko common parent component me move karna state lifting up hai.

---

# 50 — 🎯 React Project Workflow

```text
React Project
     ↓
Components
     ↓
JSX
     ↓
Props
     ↓
State
     ↓
Events
     ↓
Conditional Rendering
     ↓
Lists
     ↓
Forms
     ↓
API Calls
     ↓
Loading / Error Handling
     ↓
Routing
     ↓
Context / State Management
     ↓
Reusable Components
     ↓
Production Build
```

---

# 51 — ⭐ Final React Revision

```text
React
│
├── JSX
├── Components
│   ├── Functional Components
│   └── Reusable Components
│
├── Props
│
├── State
│   └── useState()
│
├── Events
│   ├── onClick
│   ├── onChange
│   └── onSubmit
│
├── Conditional Rendering
│
├── Lists
│   └── map()
│
├── Forms
│   └── Controlled Components
│
├── Hooks
│   ├── useState
│   ├── useEffect
│   ├── useContext
│   ├── useRef
│   ├── useMemo
│   └── useCallback
│
├── Context API
│
├── Custom Hooks
│
├── React Router
│
├── API
│   ├── fetch
│   └── axios
│
├── Loading / Error Handling
│
├── State Lifting
│
└── Performance
    └── React.memo
```

---

# 52 — 🚀 MERN ke liye React me kya-kya aana chahiye?

```text
✅ JavaScript ES6+
✅ JSX
✅ Components
✅ Props
✅ State
✅ useState
✅ useEffect
✅ useRef
✅ useContext
✅ Forms
✅ Events
✅ Conditional Rendering
✅ map()
✅ API Integration
✅ fetch / Axios
✅ React Router
✅ Context API
✅ Custom Hooks
✅ Authentication Flow
✅ JWT handling
✅ Protected Routes
✅ Error Handling
✅ Loading States
✅ Git/GitHub
```

---

# END — REACT COMPLETE DOCUMENTATION
