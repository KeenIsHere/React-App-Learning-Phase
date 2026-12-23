# 04 — React (Modern UI with Vite & React Router)

In [03-javascript.md](./03-javascript.md), you built a Todo List by manually calling `document.createElement` and `list.innerHTML = ""`. That works for small apps, but becomes painful on large apps. **React** fixes that: you describe **what the screen should look like for your current data**, and React updates the real DOM automatically!

**Navigation:** [← 03-javascript.md](./03-javascript.md) | [Course Home](./README.md) | [Next: 05-troubleshooting.md →](./05-troubleshooting.md)

> [!NOTE]
> **Versions verified on Dec 23, 2026:** **React `19` (`19.3.x`)**, **Vite `8.4.5`** (`create-vite` `9.4.2`), **React Router `v8` (`8.5.5`)**, **Node.js Active LTS `26` (*Lithium*)**.
> **Testing note:** React/Vite browser examples were **not** scaffolded or executed in a headless browser in this environment—run them locally with `npm run dev` to see the live app.

---

## Table of Contents

1. [Introduction: Why React?](#1-introduction-why-react)
2. [Setup: Create a React App With Vite (Never CRA!)](#2-setup-create-a-react-app-with-vite-never-cra)
3. [Learning Objectives](#3-learning-objectives)
4. [Core Concepts (Easiest to Hardest)](#4-core-concepts-easiest-to-hardest)
   - [4.1 JSX](#41-jsx)
   - [4.2 Components & Component Tree](#42-components--component-tree)
   - [4.3 Props (One-Way Data Flow)](#43-props-one-way-data-flow)
   - [4.4 State & `useState`](#44-state--usestate)
   - [4.5 Events in React](#45-events-in-react)
   - [4.6 Conditional Rendering](#46-conditional-rendering)
   - [4.7 Lists and Keys](#47-lists-and-keys)
   - [4.8 Controlled Forms](#48-controlled-forms)
   - [4.9 Side Effects & `useEffect`](#49-side-effects--useeffect)
   - [4.10 `useRef`](#410-useref)
   - [4.11 `useContext`](#411-usecontext)
   - [4.12 Custom Hooks](#412-custom-hooks)
   - [4.13 API Calls in React (Loading, Error, Success)](#413-api-calls-in-react-loading-error-success)
   - [4.14 React Router v8](#414-react-router-v8)
   - [4.15 Folder Organization](#415-folder-organization)
   - [4.16 Build & Deploy](#416-build--deploy)
5. [Mini Project: Multi-Page Task Tracker App](#5-mini-project-multi-page-task-tracker-app)
6. [Troubleshooting for React & Vite](#6-troubleshooting-for-react--vite)
7. [Key Words, Cheat Sheet & 10 Interview Questions](#7-key-words-cheat-sheet--10-interview-questions)

---

## 1. Introduction: Why React?

- **What it is:** **React** is a popular JavaScript **UI library** created by Meta for building interactive **Single-Page Applications (SPAs)** out of reusable pieces called **components**.
- **Why it exists:** Updating the DOM manually (`querySelector`, `appendChild`) gets buggy as apps grow. In React, **UI = function(state)**: whenever your data changes, React re-renders only what changed.
- **Where it is used:** Facebook, Instagram, Netflix, Airbnb, Shopify dashboards, and most modern company front-end teams.

```mermaid
flowchart LR
    State["Data changes (State)"] --> React["React compares Virtual DOM"] --> DOM["Updates only changed real DOM parts"]
```

---

## 2. Setup: Create a React App With Vite (Never CRA!)

> [!WARNING]
> Do **not** use `create-react-app` (CRA)—it is deprecated and slow. Always use **Vite** (or a framework like Next.js/React Router).

1. Open your terminal inside `web-learning`.
2. Run:
   ```bash
   npm create vite@latest my-first-react -- --template react
   cd my-first-react
   npm install
   npm run dev
   ```
3. Open the local URL shown in the terminal (usually `http://localhost:5173`).

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Command | Meaning |
| --- | --- |
| `npm create vite@latest` | Runs the latest Vite project generator. |
| `my-first-react` | Name of the new project folder to create. |
| `-- --template react` | Picks the **React + JavaScript** starter template automatically. |
| `cd my-first-react` | Moves into the new project folder. |
| `npm install` | Downloads all packages listed in `package.json` into `node_modules/`. |
| `npm run dev` | Starts Vite's fast dev server with instant Hot Module Replacement (HMR). |

</details>

### Understanding Vite Project Folders
```text
my-first-react/
├── index.html          # Single HTML shell with <div id="root"></div>
├── package.json        # Project name, scripts (dev, build), and dependencies
├── vite.config.js      # Vite build & dev-server configuration
├── node_modules/       # Installed packages (NEVER edit or commit to Git)
└── src/
    ├── main.jsx        # Entry point: mounts <App /> into #root
    ├── App.jsx         # Your main root React component
    └── index.css       # Global CSS styles
```

---

## 3. Learning Objectives

By the end of this file, you will be able to:
- Scaffold, run, and build a React 19 app using **Vite**.
- Write clean **JSX**, reusable **components**, and pass data via **props**.
- Manage interactivity with **`useState`**, events, conditional rendering, lists with `key`s, and controlled forms.
- Handle side effects and APIs with **`useEffect`**, **`useRef`**, **`useContext`**, and **custom hooks**.
- Add multi-page navigation with **React Router v8**.
- Organize folders professionally and run a production build (`npm run build`).

---

## 4. Core Concepts (Easiest to Hardest)

### 4.1 JSX

- **Simple explanation:** **JSX** lets you write HTML-like code directly inside JavaScript files (`.jsx`). Behind the scenes, Vite turns JSX into regular JavaScript calls.
- **4 Golden JSX Rules:**
  1. Return **one single root element** (wrap siblings in `<div>...</div>` or a Fragment `<>...</>`).
  2. Use **`className`** instead of `class` (`class` is a reserved JS word).
  3. Close **every** tag (`<img />`, `<input />`, `<br />`).
  4. Use curly braces **`{ }`** to embed any JavaScript expression.
- **Real-world analogy:** Writing a **fill-in-the-blank letter** where `{name}` gets replaced with the real person's name when printed.
- **Diagram:**

```mermaid
flowchart LR
    JSX["JSX: &lt;h1&gt;Hi {name}&lt;/h1&gt;"] --> Vite["Vite / Compiler"] --> JS["JS: React.createElement('h1', ...)"] --> DOM["Real Browser HTML"]
```

- **Runnable code example:**

```jsx
function Welcome() {
  const name = "Alex";
  return (
    <>
      <h1 className="title">Hello, {name}!</h1>
      <p>2 + 3 = {2 + 3}</p>
    </>
  );
}
```

- **Expected output:** Heading **Hello, Alex!** and paragraph `2 + 3 = 5`.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `function Welcome()` | A React component is just a JS function starting with a **Capital letter**. |
| `<>` ... `</>` | **React Fragment** — groups elements without adding an extra `<div>` to the HTML. |
| `className="title"` | React's version of HTML's `class="title"`. |
| `{name}` / `{2 + 3}` | Curly braces switch from JSX back into JavaScript expressions. |

</details>

- **Real-world use:** Every single visible piece of a React app uses JSX.
- **Common mistakes & fixes:**
  - *Mistake:* Returning two sibling tags without `<>...</>`. → *Fix:* Wrap them in a single parent or `<>...</>`.

---

### 4.2 Components & Component Tree

- **Simple explanation:** A **component** is a reusable UI function (always **PascalCase**, like `ProfileCard`). You build big apps by nesting small components inside larger ones—forming a **Component Tree**.
- **Real-world analogy:** **LEGO bricks**. A `Button` brick, a `Navbar` piece, and a `ProfileCard` piece snap together to build an entire house (`App`).
- **Diagram (Component Tree):**

```mermaid
flowchart TD
    App["App"] --> Header["Header"]
    App --> Main["Main"]
    App --> Footer["Footer"]
    Main --> Card1["ProfileCard (Alex)"]
    Main --> Card2["ProfileCard (Priya)"]
```

- **Runnable code example:**

```jsx
function Badge() {
  return <span className="badge">Intern</span>;
}

export default function App() {
  return (
    <main>
      <h1>Team</h1>
      <Badge />
      <Badge />
    </main>
  );
}
```

- **Expected output:** Heading **Team** followed by two reusable **Intern** badges.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `function Badge()` | Defines a small reusable component (Capital `B` required so React knows it is a component, not an HTML tag!). |
| `export default function App()` | Exports `App` so `src/main.jsx` can render it. |
| `<Badge />` | Uses the component just like an HTML tag—you can reuse it as many times as you want! |

</details>

- **Real-world use:** Reusable `ProductCard` in a **shopping cart**, `TaskItem` in a **todo list**.
- **Common mistakes & fixes:**
  - *Mistake:* Naming a component `function badge()` lowercase. → *Fix:* React thinks `<badge>` is an unknown HTML tag! Always capitalize component names.

---

### 4.3 Props (One-Way Data Flow)

- **Simple explanation:** **Props** (*properties*) let a **parent** component pass data **down** to a **child** component—just like function arguments! Props are **read-only** (a child must never edit its own props).
- **Real-world analogy:** Printing custom **name tags**. The `ProfileCard` template is the blank card; `name="Alex"` and `role="Intern"` are the details printed on it.
- **Diagram (One-Way Data Flow):**

```mermaid
flowchart TD
    Parent["Parent: App (owns data)"] -->|"props flow DOWN (name, role)"| Child["Child: ProfileCard (displays data)"]
    Child -->|"events bubble UP (onClick callback)"| Parent
```

- **Runnable code example:**

```jsx
function ProfileCard({ name, role, children }) {
  return (
    <article className="profile-card">
      <h2>{name}</h2>
      <p>{role}</p>
      {children}
    </article>
  );
}

export default function App() {
  return (
    <ProfileCard name="Alex Rivera" role="Front-End Intern">
      <button type="button">Say Hi</button>
    </ProfileCard>
  );
}
```

- **Expected output:** A card displaying **Alex Rivera**, `Front-End Intern`, and the **Say Hi** button inside it.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `{ name, role, children }` | Destructures the `props` object passed into `ProfileCard`. |
| `children` | Special built-in prop containing whatever JSX is placed **between** `<ProfileCard>...</ProfileCard>`. |
| `name="Alex Rivera"` | Passes a string prop from parent `App` to child `ProfileCard`. |

</details>

- **Real-world use:** Passing user info into a **profile card**, product price into a **shopping cart** row.
- **Common mistakes & fixes:**
  - *Mistake:* Passing a number as a string `age="22"` when you need math. → *Fix:* Wrap numbers/booleans/objects in curly braces: `age={22}`.

---

### 4.4 State & `useState`

- **Simple explanation:** A normal `let count = 0` variable does **not** tell React to redraw the screen when it changes. **State** (`useState`) is a component's **memory**—updating it via its setter function triggers a **re-render**.
- **Real-world analogy:** A **scoreboard** at a match. Calling `setCount` flips the number on the scoreboard so everyone in the stadium sees the update.
- **Diagram (Render Cycle):**

```mermaid
flowchart LR
    Init["Initial Render: count = 0"] --> Click["User clicks button"] --> Set["setCount(count + 1)"] --> ReRender["React re-renders UI: count = 1"]
```

- **Runnable code example:**

```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button type="button" onClick={() => setCount((c) => c + 1)}>
      Clicks: {count}
    </button>
  );
}
```

- **Expected output:** Button starts at `Clicks: 0`. Every click updates the screen to `Clicks: 1`, `Clicks: 2`, etc.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Code | Meaning |
| --- | --- |
| `import { useState } from "react";` | Imports the `useState` **hook** from React. |
| `const [count, setCount] = useState(0);` | Array destructuring: `count` is the current value (starts at `0`), `setCount` is the function that updates it and re-renders. |
| `setCount((c) => c + 1)` | Functional updater — safely computes the next state from the latest value `c`. |

</details>

- **Real-world use:** Cart item quantity, open/closed modal toggle, **todo list** items array.
- **Common mistakes & fixes:**
  - *Mistake:* Mutating state directly (`items.push(newItem)`). → *Fix:* Always pass a **new** array/object using spread: `setItems([...items, newItem])`.

---

### 4.5 Events in React

- **Simple explanation:** React events use **camelCase** (`onClick`, `onChange`, `onSubmit`) and receive a **function** (not a string or an immediate call!).
- **Real-world analogy:** Leaving your phone number (`onClick={handleClick}`) instead of dialing right now (`onClick={handleClick()}`).
- **Diagram:**

```mermaid
flowchart LR
    Good["onClick={handleClick} (Pass function)"] --> Wait["Waits for user click ✅"]
    Bad["onClick={handleClick()} (Calls immediately!)"] --> Crash["Runs during render ❌"]
```

- **Runnable code example:**

```jsx
export default function AlertButton() {
  function handleClick() {
    alert("Button clicked!");
  }

  return (
    <button type="button" onClick={handleClick}>
      Click Me
    </button>
  );
}
```

- **Expected output:** Clicking **Click Me** pops up an alert saying `Button clicked!`

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `onClick={handleClick}` | Passes the function **reference** (no `()`!) so React runs it only when clicked. |
| Need an argument? | Wrap in an arrow: `onClick={() => handleDelete(id)}`. |

</details>

- **Real-world use:** Delete buttons in a **todo list**, "Add to Cart" buttons in a **shopping cart**.
- **Common mistakes & fixes:**
  - *Mistake:* Writing `onClick={setCount(count + 1)}` → triggers **infinite re-render**! → *Fix:* Wrap it: `onClick={() => setCount(count + 1)}`.

---

### 4.6 Conditional Rendering

- **Simple explanation:** Show or hide UI based on state using standard JavaScript: **ternary** (`? :`), **logical AND** (`&&`), or an **early `return`**.
- **Real-world analogy:** A shop door sign flipping between **"Open"** and **"Closed"**.
- **Diagram:**

```mermaid
flowchart TD
    Check{"isLoggedIn?"} -->|true| Dash["Render &lt;Dashboard /&gt;"]
    Check -->|false| Login["Render &lt;LoginForm /&gt;"]
```

- **Runnable code example:**

```jsx
export default function StatusBanner({ isLoggedIn, hasError }) {
  return (
    <div>
      {isLoggedIn ? <p>Welcome back!</p> : <p>Please log in.</p>}
      {hasError && <p className="error">Something went wrong.</p>}
    </div>
  );
}
```

- **Expected output:** Shows `Welcome back!` when logged in, otherwise `Please log in.` Shows the error message only when `hasError` is `true`.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Expression | Meaning |
| --- | --- |
| `condition ? <A /> : <B />` | Renders `<A />` if true, `<B />` if false. |
| `condition && <Error />` | Renders `<Error />` only when `condition` is truthy. |

</details>

- **Real-world use:** Showing a loading spinner, empty **shopping cart** message, or **login form** error.
- **Common mistakes & fixes:**
  - *Mistake:* Writing `{items.length && <List />}` — renders a stray **`0`** on screen when empty! → *Fix:* Write `{items.length > 0 && <List />}`.

---

### 4.7 Lists and Keys

- **Simple explanation:** Render arrays of data with `.map()`. Give every top-level returned item a unique, stable **`key`** prop so React can efficiently track additions, edits, and deletions.
- **Real-world analogy:** Putting a **unique student ID sticker** on every exam paper so shuffling the stack never confuses whose score is whose.
- **Diagram:**

```mermaid
flowchart LR
    Data["[{ id: 1, text: 'Learn JSX' }, { id: 2, text: 'Learn Hooks' }]"] --> Map[".map()"] --> LI["&lt;li key={1}&gt;, &lt;li key={2}&gt;"]
```

- **Runnable code example:**

```jsx
const tasks = [
  { id: "t1", text: "Read React docs" },
  { id: "t2", text: "Build a component" },
];

export default function TaskList() {
  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>{task.text}</li>
      ))}
    </ul>
  );
}
```

- **Expected output:** A bulleted list with `Read React docs` and `Build a component`, with **zero** console warnings.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `tasks.map((task) => ...)` | Turns each task object into an `<li>` JSX element. |
| `key={task.id}` | Unique, stable identifier (never visible in HTML, used internally by React). |

</details>

- **Real-world use:** Every **todo list**, **shopping cart**, notification feed, or search result list.
- **Common mistakes & fixes:**
  - *Mistake:* Missing `key` warning, or using array `index` as key when items can be deleted/reordered. → *Fix:* Use a real unique `id`.

---

### 4.8 Controlled Forms

- **Simple explanation:** In a **controlled input**, React **state** is the single source of truth: the input displays `value={text}` and updates state via `onChange={(e) => setText(e.target.value)}`.
- **Real-world analogy:** A **puppet** whose strings (`value` and `onChange`) are held cleanly by React state.
- **Diagram:**

```mermaid
flowchart LR
    Type["User types 'A'"] --> Change["onChange fires"] --> State["setText('A')"] --> Value["input displays value={text}"]
```

- **Runnable code example (Login Form):**

```jsx
import { useState } from "react";

export default function LoginForm() {
  const [email, setEmail] = useState("");

  function handleSubmit(event) {
    event.preventDefault();
    alert(`Submitting: ${email}`);
    setEmail("");
  }

  return (
    <form onSubmit={handleSubmit}>
      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        required
      />
      <button type="submit">Log In</button>
    </form>
  );
}
```

- **Expected output:** Typing updates `email` state live; clicking **Log In** prevents page reload, alerts the email, and clears the input box.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `htmlFor="email"` | JSX version of HTML's `for="email"` (`for` is reserved in JS). |
| `value={email}` | Locks the input's displayed text to React state. |
| `onChange={(e) => setEmail(e.target.value)}` | Updates state on every keystroke (`e.target.value` is the input's current text). |
| `event.preventDefault()` | Stops the browser from reloading the page on submit. |

</details>

- **Real-world use:** **Login form**, search bar, checkout form, adding a **todo list** task.
- **Common mistakes & fixes:**
  - *Mistake:* Setting `value={email}` without `onChange` → input freezes and refuses typing! → *Fix:* Always pair `value` with `onChange`.

---

### 4.9 Side Effects & `useEffect`

- **Simple explanation:** A **side effect** is anything outside rendering JSX—like calling an API, starting a timer, or saving to `localStorage`. `useEffect(fn, deps)` runs that code **after** React renders.
  - Dependency array `[]`: runs **once** when the component first appears (mounts).
  - Dependency array `[count]`: runs on mount **and** whenever `count` changes.
  - Returning a **cleanup function** stops timers or cancels requests when the component disappears (unmounts).
- **Real-world analogy:** Turning on a **room heater** when you walk in (effect) and turning it **off** when you leave (cleanup).
- **Diagram (`useEffect` Lifecycle):**

```mermaid
flowchart TD
    Mount["Component renders"] --> Effect["useEffect runs"]
    Effect --> Change{"Did a dependency change?"}
    Change -->|Yes| Cleanup1["Run cleanup (if any)"] --> Effect
    Change -->|Unmount| Cleanup2["Run final cleanup"]
```

- **Runnable code example:**

```jsx
import { useEffect, useState } from "react";

export default function TitleCounter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Count: ${count}`;
  }, [count]);

  return (
    <button type="button" onClick={() => setCount((c) => c + 1)}>
      Count: {count}
    </button>
  );
}
```

- **Expected output:** Every click updates both the button text **and** the browser tab title to `Count: 1`, `Count: 2`, etc.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `useEffect(() => { ... }, [count]);` | Runs the callback after render whenever `count` changes. |
| `document.title = ...` | External browser API change (a side effect!). |
| `[count]` | **Dependency array** — tells React exactly which values this effect depends on. |

</details>

- **Real-world use:** Fetching API data on page load, syncing **todo list** to `localStorage`, starting/stopping intervals.
- **Common mistakes & fixes:**
  - *Mistake:* Updating state inside `useEffect` without a dependency array → **infinite re-render loop!** → *Fix:* Always provide the correct dependency array (`[]` or `[neededValue]`).

---

### 4.10 `useRef`

- **Simple explanation:** **`useRef`** holds a mutable value (`ref.current`) that **does NOT trigger a re-render** when changed. It is most commonly used to grab a real DOM element (like focusing an input box).
- **Real-world analogy:** A **sticky note inside your pocket**—you can change what is written on it quietly without announcing it to the whole room.
- **Diagram:**

```mermaid
flowchart LR
    State["useState change"] --> Re["Triggers re-render"]
    Ref["useRef.current change"] --> NoRe["Does NOT re-render (DOM handle / timer ID)"]
```

- **Runnable code example:**

```jsx
import { useRef } from "react";

export default function FocusInput() {
  const inputRef = useRef(null);

  function handleFocus() {
    inputRef.current?.focus();
  }

  return (
    <div>
      <input ref={inputRef} type="text" placeholder="Type here..." />
      <button type="button" onClick={handleFocus}>
        Focus Input
      </button>
    </div>
  );
}
```

- **Expected output:** Clicking **Focus Input** moves the blinking typing cursor straight into the text box.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `const inputRef = useRef(null);` | Creates `{ current: null }`. |
| `ref={inputRef}` | React automatically attaches the real `<input>` DOM node to `inputRef.current`. |
| `inputRef.current?.focus()` | Calls the native DOM `.focus()` method safely (optional chaining `?.` avoids errors if null). |

</details>

- **Real-world use:** Auto-focusing a search bar or **login form** input, storing timer IDs.
- **Common mistakes & fixes:**
  - *Mistake:* Reading `ref.current` to render visible UI numbers (won't update on screen!). → *Fix:* Use `useState` for anything the user needs to see change.

---

### 4.11 `useContext`

- **Simple explanation:** Passing props down 5 levels deep is called **prop drilling**. **`useContext`** lets a parent **broadcast** shared data (like theme `light`/`dark` or logged-in `user`) so any nested child can read it directly.
- **Real-world analogy:** **Wi-Fi** in a building—every room connects directly without running a cable from floor 1 to floor 5.
- **Diagram (Prop Drilling vs `useContext`):**

```mermaid
flowchart TD
    subgraph Drilling["Without Context (Prop Drilling)"]
        A1["App (theme)"] --> B1["Layout (passes theme)"] --> C1["Header (passes theme)"] --> D1["Button (uses theme)"]
    end
    subgraph Ctx["With useContext"]
        A2["ThemeProvider (theme)"] -.->|"direct access"| D2["Button (useContext)"]
    end
```

- **Runnable code example:**

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext("light");

function ThemeButton() {
  const { theme, toggle } = useContext(ThemeContext);
  return (
    <button type="button" onClick={toggle}>
      Current theme: {theme}
    </button>
  );
}

export default function App() {
  const [theme, setTheme] = useState("light");
  const toggle = () => setTheme((t) => (t === "light" ? "dark" : "light"));

  return (
    <ThemeContext.Provider value={{ theme, toggle }}>
      <ThemeButton />
    </ThemeContext.Provider>
  );
}
```

- **Expected output:** Button displays `Current theme: light` and toggles to `dark` on click.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `createContext("light")` | Creates the context channel. |
| `<ThemeContext.Provider value={...}>` | Wraps components that should receive the shared data. |
| `useContext(ThemeContext)` | Reads the nearest Provider's `value` directly inside any child component. |

</details>

- **Real-world use:** Light/dark theme, logged-in user profile, **shopping cart** global count.
- **Common mistakes & fixes:**
  - *Mistake:* Calling `useContext` outside its `<Provider>`. → *Fix:* Make sure the consumer component is wrapped inside `<ThemeContext.Provider>`.

---

### 4.12 Custom Hooks

- **Simple explanation:** A **custom hook** is a reusable JavaScript function whose name **starts with `use`** (like `useLocalStorage`) and calls built-in hooks (`useState`, `useEffect`). It extracts repeated logic out of components cleanly.
- **Real-world analogy:** Creating a **custom shortcut button** on your desk for a 5-step task you do every day.
- **Diagram:**

```mermaid
flowchart LR
    Hook["useLocalStorage('tasks', [])"] --> C1["TasksPage uses it"]
    Hook --> C2["SettingsPage uses it"]
```

- **Runnable code example:**

```jsx
import { useEffect, useState } from "react";

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const saved = localStorage.getItem(key);
    return saved ? JSON.parse(saved) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue];
}
```

- **Expected output:** Behaves just like `useState`, but automatically saves and loads from browser `localStorage`!

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `export function useLocalStorage(key, initialValue)` | Name **must** start with `use` so React's hook rules apply. |
| `useState(() => ...)` | Lazy initializer — reads `localStorage` only once on first render. |
| `useEffect(..., [key, value])` | Automatically saves updated `value` whenever it changes. |
| `return [value, setValue];` | Returns the same friendly pair shape as `useState`. |

</details>

- **Real-world use:** `useFetch`, `useLocalStorage`, `useDebounce` (search input).
- **Common mistakes & fixes:**
  - *Mistake:* Calling a hook inside an `if` statement or loop. → *Fix:* **Rules of Hooks:** only call hooks at the **top level** of React components or custom hooks.

---

### 4.13 API Calls in React (Loading, Error, Success)

- **Simple explanation:** Every real API call should track **three UI states**: `loading` (`true` while waiting), `error` (friendly message if it fails), and `data` (the result when it succeeds).
- **Real-world analogy:** A food delivery tracker showing **"Preparing..."** (`loading`), **"Could not reach restaurant"** (`error`), or **"Delivered!"** (`data`).
- **Diagram:**

```mermaid
flowchart LR
    Start["Mount"] --> Load["loading = true"] --> Fetch["fetch(url)"]
    Fetch -->|OK| Success["data = result, loading = false"]
    Fetch -->|Fail| Err["error = msg, loading = false"]
```

- **Runnable code example (requires internet):**

```jsx
import { useEffect, useState } from "react";

export default function TodoViewer() {
  const [todo, setTodo] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState("");

  useEffect(() => {
    async function load() {
      try {
        const res = await fetch("https://jsonplaceholder.typicode.com/todos/1");
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const json = await res.json();
        setTodo(json);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    }
    load();
  }, []);

  if (loading) return <p>Loading...</p>;
  if (error) return <p className="error">Error: {error}</p>;
  return <p>Todo: {todo.title}</p>;
}
```

- **Expected output:** Briefly shows `Loading...`, then shows `Todo: delectus aut autem` (or an error message if offline).

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `useEffect(() => { async function load() { ... } load(); }, []);` | React's `useEffect` callback itself cannot be `async`, so we define an `async` helper inside and call it immediately. |
| `finally { setLoading(false); }` | Turns off the loading state whether the request succeeded or failed. |
| Early `if (loading) return ...` | Keeps the success JSX super clean (no need for `todo?.title`!). |

</details>

- **Real-world use:** Dashboards, product catalogs, user profiles.
- **Common mistakes & fixes:**
  - *Mistake:* Writing `useEffect(async () => { ... }, [])`. → *Fix:* Define an `async function` **inside** the effect and call it.

---

### 4.14 React Router v8

- **Simple explanation:** In a Single-Page App, **React Router** (`react-router`, current stable **v8.5.5**) lets users switch between URLs (`/`, `/tasks`, `/tasks/1`) smoothly **without** reloading the whole browser page.
- **Install:**
  ```bash
  npm install react-router
  ```
- **Real-world analogy:** Flipping tabs inside a **single binder** instead of walking to a library for a brand-new book every time.
- **Diagram (Client-Side Routing Flow):**

```mermaid
flowchart LR
    Click["User clicks &lt;Link to='/about'&gt;"] --> Router["React Router updates URL"] --> Match["Matches &lt;Route path='/about'&gt;"] --> Render["Renders &lt;About /&gt; (No page reload!)"]
```

- **Runnable code example (`src/App.jsx`):**

```jsx
import { BrowserRouter, Routes, Route, Link, useParams } from "react-router";

function Home() {
  return <h2>Home Page</h2>;
}

function TaskDetail() {
  const { id } = useParams();
  return <h2>Viewing Task #{id}</h2>;
}

function NotFound() {
  return <h2>404 — Page Not Found</h2>;
}

export default function App() {
  return (
    <BrowserRouter>
      <nav style={{ display: "flex", gap: "1rem" }}>
        <Link to="/">Home</Link>
        <Link to="/tasks/42">Task 42</Link>
      </nav>

      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/tasks/:id" element={<TaskDetail />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

- **Expected output:** Clicking **Home** or **Task 42** switches the heading and browser URL immediately with no page flicker. Unknown URLs show `404 — Page Not Found`.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `<BrowserRouter>` | Wraps the app to listen to browser URL changes. |
| `<Link to="/tasks/42">` | Navigates like `<a>` **without** reloading the page. |
| `<Route path="/tasks/:id" ... />` | `:id` is a **dynamic URL parameter** matched by `useParams()`. |
| `<Route path="*" ... />` | Catch-all route for 404 pages. |

</details>

- **Real-world use:** Every multi-page app (`/login`, `/cart`, `/profile`, `/products/:id`).
- **Common mistakes & fixes:**
  - *Mistake:* Using `<a href="/tasks/42">` instead of `<Link to="/tasks/42">`. → *Fix:* `<a>` causes a full reload and wipes React state! Always use `<Link>` for internal routes.

---

### 4.15 Folder Organization

As your React app grows past 3–4 files, organize `src/` by **purpose**:

```text
src/
├── components/   # Reusable UI bricks (Button.jsx, ProfileCard.jsx, Navbar.jsx)
├── pages/        # Full screens/routes (HomePage.jsx, TaskDetailPage.jsx)
├── hooks/        # Custom hooks (useLocalStorage.js)
├── context/      # Shared context providers (ThemeContext.jsx)
├── services/     # API fetch helpers (api.js)
├── App.jsx       # Route definitions and layout shell
└── main.jsx      # App entry point
```

---

### 4.16 Build & Deploy

When you are ready to share your app online:

```bash
npm run build
npm run preview
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Command | Meaning |
| --- | --- |
| `npm run build` | Vite bundles and optimizes your React app into plain HTML/CSS/JS inside a **`dist/`** folder. |
| `npm run preview` | Serves the production `dist/` folder locally so you can test before deploying. |

</details>

**Free static hosting options:** Upload or connect your GitHub repo to **Vercel**, **Netlify**, or **Cloudflare Pages** (build command: `npm run build`, output folder: `dist`). *(For React Router SPAs, add a fallback rule so refreshing `/tasks/42` serves `index.html`.)*

---

## 5. Mini Project: Multi-Page Task Tracker App

Inside a fresh Vite React project (`npm create vite@latest task-tracker -- --template react && cd task-tracker && npm install && npm install react-router`), create these files:

1. **`src/hooks/useLocalStorage.js`** — reuse the exact hook from [Section 4.12](#412-custom-hooks).
2. **`src/context/ThemeContext.jsx`:**
```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [dark, setDark] = useState(false);
  const toggleTheme = () => setDark((d) => !d);
  return (
    <ThemeContext.Provider value={{ dark, toggleTheme }}>
      <div
        style={{
          minHeight: "100vh",
          padding: "1.5rem",
          backgroundColor: dark ? "#0f172a" : "#f8fafc",
          color: dark ? "#f8fafc" : "#0f172a",
        }}
      >
        {children}
      </div>
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  return useContext(ThemeContext);
}
```

3. **`src/App.jsx`:**
```jsx
import { useState } from "react";
import { BrowserRouter, Routes, Route, Link, useParams } from "react-router";
import { ThemeProvider, useTheme } from "./context/ThemeContext";
import { useLocalStorage } from "./hooks/useLocalStorage";

function Navbar() {
  const { dark, toggleTheme } = useTheme();
  return (
    <header style={{ display: "flex", justifyContent: "space-between", marginBottom: "1.5rem" }}>
      <nav style={{ display: "flex", gap: "1rem" }}>
        <Link to="/" style={{ color: "inherit" }}>Tasks</Link>
        <Link to="/about" style={{ color: "inherit" }}>About</Link>
      </nav>
      <button type="button" onClick={toggleTheme}>
        {dark ? "Light Mode" : "Dark Mode"}
      </button>
    </header>
  );
}

function TasksPage({ tasks, onAdd, onToggle, onDelete }) {
  const [text, setText] = useState("");
  function handleSubmit(e) {
    e.preventDefault();
    if (!text.trim()) return;
    onAdd(text.trim());
    setText("");
  }

  return (
    <main>
      <h1>Task Tracker</h1>
      <form onSubmit={handleSubmit} style={{ display: "flex", gap: "0.5rem", marginBottom: "1rem" }}>
        <input value={text} onChange={(e) => setText(e.target.value)} placeholder="New task..." />
        <button type="submit">Add</button>
      </form>
      <ul>
        {tasks.map((task) => (
          <li key={task.id} style={{ display: "flex", gap: "0.75rem", marginBottom: "0.5rem" }}>
            <input type="checkbox" checked={task.done} onChange={() => onToggle(task.id)} />
            <Link to={`/tasks/${task.id}`} style={{ color: "inherit", textDecoration: task.done ? "line-through" : "none" }}>
              {task.text}
            </Link>
            <button type="button" onClick={() => onDelete(task.id)}>Delete</button>
          </li>
        ))}
      </ul>
    </main>
  );
}

function TaskDetailPage({ tasks }) {
  const { id } = useParams();
  const task = tasks.find((t) => String(t.id) === id);
  if (!task) return <p>Task not found. <Link to="/">Go back</Link></p>;
  return (
    <main>
      <h1>{task.text}</h1>
      <p>Status: {task.done ? "Completed" : "In Progress"}</p>
      <Link to="/">← Back to Tasks</Link>
    </main>
  );
}

export default function App() {
  const [tasks, setTasks] = useLocalStorage("react-tasks", []);
  const addTask = (text) => setTasks([...tasks, { id: Date.now(), text, done: false }]);
  const toggleTask = (id) => setTasks(tasks.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  const deleteTask = (id) => setTasks(tasks.filter((t) => t.id !== id));

  return (
    <ThemeProvider>
      <BrowserRouter>
        <Navbar />
        <Routes>
          <Route path="/" element={<TasksPage tasks={tasks} onAdd={addTask} onToggle={toggleTask} onDelete={deleteTask} />} />
          <Route path="/tasks/:id" element={<TaskDetailPage tasks={tasks} />} />
          <Route path="/about" element={<main><h1>About</h1><p>Built with React 19, Vite, and React Router.</p></main>} />
          <Route path="*" element={<p>404 — Not found</p>} />
        </Routes>
      </BrowserRouter>
    </ThemeProvider>
  );
}
```

Run `npm run dev` and test adding tasks, clicking a task to view its detail route, toggling Dark Mode, and refreshing the page!

---

## 6. Troubleshooting for React & Vite

| Error / Warning | Likely Cause | Fix |
| --- | --- | --- |
| `Each child in a list should have a unique "key" prop` | Missing `key` inside `.map()`. | Add `key={item.id}` on the outermost returned element. |
| `Too many re-renders` | Calling `setState(...)` directly in JSX or `onClick={setCount(1)}`. | Wrap in an arrow: `onClick={() => setCount(1)}`. |
| Infinite API loop inside `useEffect` | Missing dependency array `[]` or putting a recreated object inside deps. | Add `[]` if it should run once on mount. |
| Blank white screen | Uncaught JS error (check DevTools **Console**!). | Fix the first red error shown in Console (often a missing import or typo). |
| Case-sensitive import works on Mac/Win, fails on Linux/deploy | Importing `./header` when file is `Header.jsx`. | Match exact capitalization in every `import`. |

For complete step-by-step fixes, see [05-troubleshooting.md](./05-troubleshooting.md).

---

## 7. Key Words, Cheat Sheet & 10 Interview Questions

### Key Words
- **JSX** — HTML-like syntax inside JavaScript.
- **Component** — Reusable UI function starting with a Capital letter.
- **Props** — Read-only inputs passed from parent to child.
- **State (`useState`)** — Component memory that triggers re-render on change.
- **Hook** — Special `use...` function adding features to components.
- **Prop Drilling** — Passing props through many middle components unnecessarily.
- **SPA** — Single-Page Application that changes views without full reloads.

### Quick-Revision Cheat Sheet
```jsx
const [val, setVal] = useState("");
useEffect(() => { /* side effect */ return () => { /* cleanup */ }; }, [dep]);
const ref = useRef(null);
const theme = useContext(ThemeContext);
{items.map((item) => <li key={item.id}>{item.name}</li>)}
{isLoading ? <p>Loading...</p> : <p>Done</p>}
<Link to="/about">About</Link>
```

### 10 Interview Questions with Answers

1. **What is the difference between props and state?**
   *Answer:* **Props** are read-only data passed from a parent component to a child. **State** is internal, changeable data owned by a component; updating state triggers a re-render.
2. **Why does React require a `key` prop on list items?**
   *Answer:* Keys help React identify which items were added, changed, or removed so it updates the DOM accurately and efficiently.
3. **Why should we never mutate state directly (e.g., `arr.push(x)`)?**
   *Answer:* React checks if the state **reference** changed to know when to re-render. Mutating the existing array keeps the same reference, so React may skip updating the screen.
4. **What are the two main rules of Hooks?**
   *Answer:* (1) Only call hooks at the **top level** (not inside loops, conditions, or nested functions). (2) Only call hooks from React function components or custom `use...` hooks.
5. **What does the dependency array in `useEffect` do?**
   *Answer:* `[]` runs once on mount; `[a, b]` re-runs whenever `a` or `b` changes; omitting the array runs after **every** render (often causing performance bugs or infinite loops).
6. **What is a controlled component in React forms?**
   *Answer:* An input whose `value` is controlled by React state and updated via `onChange`, making React the single source of truth.
7. **When would you use `useRef` instead of `useState`?**
   *Answer:* When you need to access a DOM node directly (like `.focus()`) or store a mutable value that should persist across renders **without** triggering a re-render.
8. **What problem does `useContext` solve?**
   *Answer:* It avoids **prop drilling** by letting deeply nested components read shared data (theme, auth user, cart) directly from a Provider.
9. **Why use `<Link>` instead of `<a>` in React Router?**
   *Answer:* `<Link>` updates the URL and swaps components in JavaScript without triggering a full browser page reload (which would destroy React state).
10. **Why do we use Vite instead of Create React App?**
    *Answer:* Create React App is deprecated and slow. Vite is officially recommended for fast startups, instant Hot Module Replacement, and clean optimized production builds.

---

**Stuck on an error?** Head to [05-troubleshooting.md — Complete Troubleshooting Guide →](./05-troubleshooting.md)
