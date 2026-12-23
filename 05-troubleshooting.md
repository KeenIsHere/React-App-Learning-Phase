# 05 — Troubleshooting Guide (HTML, CSS, JS, npm, Vite & React)

Every developer—even seniors—hits errors every single day. An error message is **not** a failure; it is the computer giving you a clue! Use this guide whenever something breaks.

**Navigation:** [← 04-react.md](./04-react.md) | [Course Home](./README.md) | [Next: 06-glossary.md →](./06-glossary.md)

---

## Table of Contents

- [How to Debug Like a Senior Dev](#how-to-debug-like-a-senior-dev)
- [Environment, Node.js, npm & Vite](#environment-nodejs-npm--vite)
  - [`node` or `npm` is not recognized](#node-or-npm-is-not-recognized)
  - [PowerShell script execution blocked](#powershell-script-execution-blocked)
  - [Port already in use](#port-already-in-use)
  - [`npm install` failures](#npm-install-failures)
  - [Case-sensitive import works locally, fails on deploy](#case-sensitive-import-works-locally-fails-on-deploy)
- [HTML & CSS](#html--css)
  - [Broken image icon](#broken-image-icon)
  - [CSS not applying](#css-not-applying)
  - [`position: absolute` jumps to the page corner](#position-absolute-jumps-to-the-page-corner)
- [JavaScript & React](#javascript--react)
  - [Blank white screen](#blank-white-screen)
  - [`undefined` errors](#undefined-errors)
  - [Missing `key` warning](#missing-key-warning)
  - [Infinite re-render](#infinite-re-render)
  - [CORS error when calling an API](#cors-error-when-calling-an-api)

---

## How to Debug Like a Senior Dev

Follow this calm 5-step loop before asking for help:

```mermaid
flowchart LR
    S1["1. Read the FIRST red error message"] --> S2["2. Check exact file & line number"]
    S2 --> S3["3. Inspect values with console.log()"]
    S3 --> S4["4. Change ONE thing at a time"]
    S4 --> S5["5. Save, refresh & test again"]
```

---

## Environment, Node.js, npm & Vite

### `node` or `npm` is not recognized

- **Exact error message / symptom:**
  - Windows: `'node' is not recognized as an internal or external command, operable program or batch file.`
  - macOS / Linux: `zsh: command not found: node` or `bash: npm: command not found`
- **Likely cause:** Node.js is not installed, or your terminal was opened **before** Node.js was installed, or Node's folder was not added to your system **`PATH`**.
- **Step-by-step fix:**
  1. **Close** your terminal and VS Code completely, then reopen them.
  2. Run `node -v` and `npm -v`.
  3. If it still fails, download and re-run the **LTS** installer from [nodejs.org](https://nodejs.org/) (Windows: make sure **Add to PATH** stays checked).
  4. Reopen VS Code and run `node -v` again.
- **How to prevent it:** Always use the official LTS installer and restart terminals after installing developer tools.

---

### PowerShell script execution blocked

- **Exact error message / symptom:**
  ```text
  npm : File C:\Program Files\nodejs\npm.ps1 cannot be loaded because running scripts is disabled on this system.
  ```
- **Likely cause:** Windows PowerShell blocks unsigned scripts by default for security.
- **Step-by-step fix:**
  1. Open PowerShell in VS Code.
  2. Run this command once (it only affects your current user account):
     ```powershell
     Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
     ```
  3. Type `Y` and press Enter.
  4. Run `npm -v` to confirm it works.
  *(Alternative: Switch VS Code's terminal dropdown from PowerShell to **Command Prompt** or **Git Bash**.)*
- **How to prevent it:** Configure `RemoteSigned` once during initial setup ([00-setup.md](./00-setup.md)).

---

### Port already in use

- **Exact error message / symptom:**
  - `Error: listen EADDRINUSE: address already in use :::5173`
  - Or Vite prints: `Port 5173 is in use, trying another one...`
- **Likely cause:** Another terminal tab is already running a dev server on port `5173`.
- **Step-by-step fix:**
  1. Check your other open terminal tabs in VS Code and press **`Ctrl + C`** to stop the old server.
  2. Or simply use the new port Vite picked (e.g., `http://localhost:5174`).
  3. If a hidden process is stuck:
     - **macOS / Linux:** `lsof -i :5173` then `kill -9 <PID>`
     - **Windows (CMD):** `netstat -ano | findstr :5173` then `taskkill /PID <PID> /F`
- **How to prevent it:** Always stop `npm run dev` with `Ctrl + C` before closing a project.

---

### `npm install` failures

- **Exact error message / symptom:**
  - `npm error code ERESOLVE` (dependency conflict)
  - `npm error code ENOENT: Could not read package.json`
  - `npm error code EACCES` (permission denied) or network timeout
- **Likely cause:** Running `npm install` in the **wrong folder** (no `package.json`), flaky internet/proxy, incompatible package versions, or a corrupted `node_modules` folder.
- **Step-by-step fix:**
  1. Run `ls` (or `dir`) to verify **`package.json`** is in your current folder! If not, `cd` into the project folder first.
  2. Check your internet connection or VPN/company proxy.
  3. If `node_modules` is corrupted, delete `node_modules` and `package-lock.json`, then reinstall cleanly:
     ```bash
     npm cache clean --force
     npm install
     ```
  4. On `ERESOLVE` peer-dependency conflicts, read which two packages disagree and update them, or try `npm install --legacy-peer-deps` only as a last resort.
- **How to prevent it:** Always check `pwd` before running `npm install`, and never edit files inside `node_modules/`.

---

### Case-sensitive import works locally, fails on deploy

- **Exact error message / symptom:** `Could not resolve "./header"` during `npm run build` on Linux / Vercel / Netlify even though it works on Windows or macOS.
- **Likely cause:** Windows/macOS filesystems ignore uppercase vs lowercase; Linux servers **are case-sensitive** (`Header.jsx` ≠ `header.jsx`).
- **Step-by-step fix:**
  1. Check the exact filename in `src/`.
  2. Update your `import` line to match **letter for letter** (e.g., `import Header from "./components/Header.jsx";`).
- **How to prevent it:** Always match exact capitalization when writing every import and file path.

---

## HTML & CSS

### Broken image icon

- **Exact error message / symptom:** A tiny torn-paper icon appears instead of your image (showing your `alt` text).
- **Likely cause:** Wrong relative path, typo in extension (`.jpg` vs `.png`), or using a local disk path like `C:\Users\...`.
- **Step-by-step fix:**
  1. Put the image inside your project folder (e.g., `images/avatar.png` or `public/avatar.png` in Vite).
  2. Match the exact path (`src="./images/avatar.png"` in plain HTML, or `src="/avatar.png"` if placed in Vite's `public/` folder).
  3. Open DevTools → **Network** tab → reload to see which URL returned `404`.
- **How to prevent it:** Keep images in a clean `assets/` or `images/` folder with lowercase names and no spaces.

---

### CSS not applying

- **Exact error message / symptom:** You save CSS changes, refresh the browser, and nothing looks different.
- **Likely cause:** Missing/wrong `<link>` tag (or missing `import "./styles.css"` in React), typo in class selector (`.card` vs `card`), another rule with higher **specificity** overriding it, or missing semicolon `;`.
- **Step-by-step fix:**
  1. Right-click the element → **Inspect** → open the **Styles** tab in DevTools.
  2. If your rule does **not appear at all**: check `<link rel="stylesheet" href="./styles.css" />`, class spelling (`class="card"` vs `.card`), and whether you saved the file.
  3. If your rule **appears crossed out**: a more specific rule (like `#id` or a later rule) is winning.
  4. Hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`) to bypass browser cache.
- **How to prevent it:** Keep selectors simple (prefer reusable classes over `#id`s) and use Prettier to spot missing semicolons/braces.

---

### `position: absolute` jumps to the page corner

- **Exact error message / symptom:** A corner badge flies to the top-right corner of the entire browser window instead of your card.
- **Likely cause:** None of the parent elements have `position: relative;` (or another non-static position).
- **Step-by-step fix:**
  1. Add `position: relative;` to the immediate card/container holding the badge.
- **How to prevent it:** Think in pairs: **parent = `relative`**, **floating badge = `absolute`**.

---

## JavaScript & React

### Blank white screen

- **Exact error message / symptom:** The browser tab opens to a completely blank white page with no HTML visible.
- **Likely cause:** An uncaught JavaScript/React error crashed rendering (bad import, typo in component name, `undefined` crash, or missing `#root` div).
- **Step-by-step fix:**
  1. Open DevTools (`F12` / `Cmd+Option+I`) → click the **Console** tab.
  2. Read the **very first red error**—ignore errors below it until the first one is fixed.
  3. Click the file link on the right side of the error to jump directly to the broken line.
  4. Also check `index.html` still has `<div id="root"></div>` and `<script type="module" src="/src/main.jsx"></script>`.
- **How to prevent it:** Keep the DevTools **Console** tab open while building so you catch errors the second they happen.

---

### `undefined` errors

- **Exact error message / symptom:**
  - `TypeError: Cannot read properties of undefined (reading 'name')`
  - `TypeError: Cannot read properties of null (reading 'textContent')`
- **Likely cause:** Trying to read a property on data that has **not loaded yet** (async `fetch`), a misspelled key, a function missing `return`, or a `querySelector` returning `null`.
- **Step-by-step fix:**
  1. Add `console.log("DEBUG:", user)` right **before** the crashing line to see what value it actually holds.
  2. If data comes from an API, guard it with a loading check (`if (loading) return <p>Loading...</p>;`) or optional chaining (`user?.name`).
  3. Double-check spelling and capitalization of property names and CSS selectors.
- **How to prevent it:** Initialize React state with the right empty shape (`useState([])` for arrays, `useState(null)` + loading check for objects).

---

### Missing `key` warning

- **Exact error message / symptom:**
  ```text
  Warning: Each child in a list should have a unique "key" prop.
  ```
- **Likely cause:** Returning JSX elements inside `.map()` without a `key` prop on the **outermost** returned element.
- **Step-by-step fix:**
  1. Add a unique, stable `key` prop from your data:
     ```jsx
     {todos.map((todo) => (
       <li key={todo.id}>{todo.text}</li>
     ))}
     ```
  2. If wrapping in a Fragment inside `.map()`, use `<Fragment key={todo.id}>...</Fragment>` (not `<>`).
- **How to prevent it:** Always give list objects a unique `id` field when creating them.

---

### Infinite re-render

- **Exact error message / symptom:**
  - `Error: Too many re-renders. React limits the number of renders to prevent an infinite loop.`
  - Or browser freezes / Network tab fires hundreds of API calls per second.
- **Likely cause:**
  1. Calling a state setter **directly during render**: `setCount(1)` or `onClick={setCount(count + 1)}`.
  2. Updating state inside `useEffect` **without** a dependency array (or putting a value inside deps that changes every render).
- **Step-by-step fix:**
  1. Change `onClick={setCount(count + 1)}` → `onClick={() => setCount(count + 1)}`.
  2. In `useEffect`, add the dependency array: `[]` to run once on mount, or only the specific primitive values it needs.
- **How to prevent it:** Remember: **event handlers receive functions (`() => ...`), never immediate calls**.

---

### CORS error when calling an API

- **Exact error message / symptom:**
  ```text
  Access to fetch at 'https://api.example.com' from origin 'http://localhost:5173' has been blocked by CORS policy.
  ```
- **Likely cause:** The API server does not allow browsers on `localhost:5173` to read its response (a browser security rule).
- **Step-by-step fix:**
  1. Confirm the API URL is spelled properly and supports public browser access.
  2. For practice, use CORS-friendly APIs like `https://jsonplaceholder.typicode.com`.
  3. For your own backend/company API, ask the backend team to allow `http://localhost:5173` (or configure a Vite dev proxy in `vite.config.js`).
- **How to prevent it:** Check API documentation for CORS requirements before building front-end fetch calls.

---

**Forgot what a term means?** Browse [06-glossary.md — A–Z Glossary →](./06-glossary.md)
