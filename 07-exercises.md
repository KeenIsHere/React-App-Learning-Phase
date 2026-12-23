# 07 — Practice Exercises & Mini Projects (With Solutions)

Reading code helps you recognize it. **Typing and solving exercises** is how your brain actually learns to build things! Try each exercise on your own first, then click the **Solution** button to check and read the line-by-line explanation.

**Navigation:** [← 06-glossary.md](./06-glossary.md) | [Course Home](./README.md)

> [!NOTE]
> **Testing note:** Pure JavaScript solutions (`JS-1`, `JS-2`, `JS-3`) were verified locally with **Node.js `v24.2.0`**. Browser/UI solutions (HTML, CSS, DOM, and React) were **not** executed in a headless browser—test them locally with **Live Server** or **Vite** (`npm run dev`).

---

## Table of Contents

- [HTML Exercises](#html-exercises)
- [CSS Exercises](#css-exercises)
- [JavaScript Exercises](#javascript-exercises)
- [React Exercises](#react-exercises)
- [Capstone Project: Mini Storefront App](#capstone-project-mini-storefront-app)

---

## HTML Exercises

### HTML-1 (Easy): Accessible Recipe Card
- **Goal:** Create a semantic HTML page for your favorite snack recipe with a main heading, an image with `alt` text, an unordered list of ingredients, and an ordered list of steps.
- **Hint:** Use `<article>`, `<h1>`, `<h2>`, `<img />`, `<ul>`, and `<ol>`.

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Simple Sandwich Recipe</title>
  </head>
  <body>
    <main>
      <article>
        <h1>Simple Cheese Toast</h1>
        <img
          src="https://via.placeholder.com/300x200"
          alt="Warm golden cheese toast on a white plate"
          width="300"
          height="200"
        />
        <h2>Ingredients</h2>
        <ul>
          <li>2 slices of bread</li>
          <li>1 slice of cheese</li>
          <li>Butter</li>
        </ul>
        <h2>Steps</h2>
        <ol>
          <li>Butter one side of each bread slice.</li>
          <li>Place cheese between slices and toast until golden.</li>
        </ol>
      </article>
    </main>
  </body>
</html>
```

| Part | Why We Used It |
| --- | --- |
| `<article>` | Wraps a self-contained recipe card. |
| `alt="..."` | Describes the photo for screen readers and broken-image fallback. |
| `<ul>` | Order of ingredients does not matter. |
| `<ol>` | Order of cooking steps **does** matter! |

</details>

---

### HTML-2 (Medium): Accessible Login Form
- **Goal:** Build a login form with Email, Password (min 6 chars), a "Remember me" checkbox, and a Submit button. Every input must have a linked `<label>`.
- **Hint:** Match `for` on `<label>` with `id` on `<input>`.

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```html
<form action="/login" method="post">
  <div>
    <label for="login-email">Email</label>
    <input id="login-email" name="email" type="email" required />
  </div>
  <div>
    <label for="login-password">Password</label>
    <input id="login-password" name="password" type="password" minlength="6" required />
  </div>
  <div>
    <input id="remember" name="remember" type="checkbox" />
    <label for="remember">Remember me</label>
  </div>
  <button type="submit">Log In</button>
</form>
```

| Part | Why We Used It |
| --- | --- |
| `type="email"` + `required` | Browser checks for a valid email before submitting. |
| `type="password"` + `minlength="6"` | Masks characters and requires at least 6 characters. |
| `type="checkbox"` | Label sits nicely after the box and clicking the label toggles the checkbox! |

</details>

---

## CSS Exercises

### CSS-1 (Easy): Centered Profile Card
- **Goal:** Center a `300px` max-width white profile card on a soft gray full-screen background (`min-height: 100vh`) with rounded corners, padding, and a gentle hover lift.
- **Hint:** Use Flexbox on `body` (`display: flex; justify-content: center; align-items: center;`).

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #f1f5f9;
  font-family: system-ui, sans-serif;
}

.profile-card {
  width: 90%;
  max-width: 300px;
  padding: 1.5rem;
  background-color: #ffffff;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
  text-align: center;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.profile-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.08);
}
```

| Property | Why We Used It |
| --- | --- |
| `min-height: 100vh` | Gives `body` full screen height so vertical centering works. |
| `justify-content: center; align-items: center;` | Centers the card horizontally AND vertically. |
| `transition` on `.profile-card` | Smoothly lifts on hover and settles back down on mouse leave. |

</details>

---

### CSS-2 (Medium): Responsive 3-Tier Pricing Grid
- **Goal:** Arrange 3 pricing cards (`Starter`, `Pro`, `Team`) side by side on desktop and stacked cleanly on mobile using **CSS Grid**.
- **Hint:** `grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));`.

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```css
.pricing-grid {
  width: 90%;
  max-width: 900px;
  margin: 2rem auto;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}

.price-card {
  padding: 1.5rem;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
  background-color: #ffffff;
}

.price-card.featured {
  border: 2px solid #2563eb;
}
```

| Part | Why We Used It |
| --- | --- |
| `auto-fit` + `minmax(220px, 1fr)` | Automatically switches from 3 columns on desktop to 1 column on phone. |
| `.price-card.featured` | Targets cards that have **both** classes to highlight the recommended plan. |

</details>

---

## JavaScript Exercises

### JS-1 (Easy): Grade Checker Function
- **Goal:** Write an arrow function `getGrade(score)` returning `"A"` (90+), `"B"` (75+), `"C"` (50+), or `"Fail"` (<50).
- **Expected output:** `getGrade(92)` → `"A"`, `getGrade(80)` → `"B"`, `getGrade(60)` → `"C"`, `getGrade(40)` → `"Fail"`.

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```js
const getGrade = (score) =>
  score >= 90 ? "A" : score >= 75 ? "B" : score >= 50 ? "C" : "Fail";

console.log(getGrade(92), getGrade(80), getGrade(60), getGrade(40));
// Output: A B C Fail
```

| Part | What It Does |
| --- | --- |
| `score >= 90 ? "A" : ...` | Checks highest threshold first, falling through only if false. |
| Arrow function without `{ }` | Automatically returns the evaluated string. |

</details>

---

### JS-2 (Medium): Shopping Cart Calculator (`reduce`, `filter`, `map`)
- **Goal:** Given an array of cart items (`{ name, price, qty }`), compute:
  1. `total`: total price (`price * qty` summed across all items).
  2. `pricey`: array of item **names** whose unit `price >= 200`.
- **Expected output:** `1500` and `[ 'Shirt', 'Cap' ]`.

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```js
const items = [
  { name: "Shirt", price: 500, qty: 2 },
  { name: "Cap", price: 200, qty: 1 },
  { name: "Socks", price: 100, qty: 3 },
];

const total = items.reduce((sum, item) => sum + item.price * item.qty, 0);
const pricey = items
  .filter((item) => item.price >= 200)
  .map((item) => item.name);

console.log(total, pricey);
// Output: 1500 [ 'Shirt', 'Cap' ]
```

| Line | What It Does |
| --- | --- |
| `.reduce(..., 0)` | Starts `sum` at `0` and adds `500*2 + 200*1 + 100*3 = 1500`. |
| `.filter(...).map(...)` | First keeps items `>= 200`, then extracts just their `name` strings! |

</details>

---

### JS-3 (Challenge): Classic FizzBuzz (1 to 15)
- **Goal:** Loop from `1` to `15`. Print `"FizzBuzz"` if divisible by both 3 and 5, `"Fizz"` if divisible by 3, `"Buzz"` if divisible by 5, otherwise the number itself.
- **Hint:** Use the remainder operator `%` (`i % 15 === 0`). Check `15` **first**!

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```js
const fb = [];
for (let i = 1; i <= 15; i++) {
  if (i % 15 === 0) fb.push("FizzBuzz");
  else if (i % 3 === 0) fb.push("Fizz");
  else if (i % 5 === 0) fb.push("Buzz");
  else fb.push(i);
}
console.log(fb.join(", "));
// Output: 1, 2, Fizz, 4, Buzz, Fizz, 7, 8, Fizz, Buzz, 11, Fizz, 13, 14, FizzBuzz
```

| Part | Why It Matters |
| --- | --- |
| `if (i % 15 === 0)` first | If you checked `i % 3 === 0` first, `15` would print `"Fizz"` instead of `"FizzBuzz"`! |
| `fb.join(", ")` | Turns the array into a neat comma-separated string. |

</details>

---

## React Exercises

### React-1 (Easy): Step Counter With Reset
- **Goal:** Build a `Counter` component with **`+1`**, **`-1`** (never go below `0`), and **`Reset`** buttons.

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```jsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h2>Count: {count}</h2>
      <button type="button" onClick={() => setCount((c) => Math.max(0, c - 1))}>
        -1
      </button>
      <button type="button" onClick={() => setCount((c) => c + 1)}>
        +1
      </button>
      <button type="button" onClick={() => setCount(0)}>
        Reset
      </button>
    </div>
  );
}
```

| Line | Meaning |
| --- | --- |
| `Math.max(0, c - 1)` | Keeps the count from ever dropping below `0`. |
| `setCount(0)` | Resets state back to `0` and triggers a re-render. |

</details>

---

### React-2 (Medium): Live Search Filter List
- **Goal:** Build a component with a controlled search `<input>` that filters a list of intern names live (case-insensitive) and shows `"No matches found"` when empty.

<details>
<summary>🔍 Preview: Solution & line-by-line explanation</summary>

```jsx
import { useState } from "react";

const interns = ["Alex Rivera", "Priya Nair", "Sam Chen", "Maya Patel"];

export default function InternSearch() {
  const [query, setQuery] = useState("");
  const filtered = interns.filter((name) =>
    name.toLowerCase().includes(query.trim().toLowerCase())
  );

  return (
    <div>
      <input
        type="search"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search interns..."
      />
      {filtered.length === 0 ? (
        <p>No matches found.</p>
      ) : (
        <ul>
          {filtered.map((name) => (
            <li key={name}>{name}</li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

| Part | Meaning |
| --- | --- |
| Derived `filtered` variable | Notice we do **not** put `filtered` in extra `useState`—computing it directly during render keeps state simple and never out of sync! |
| `toLowerCase()` on both sides | Makes search ignore uppercase vs lowercase. |

</details>

---

## Capstone Project: Mini Storefront App

Combine **everything from `00-setup.md` through `04-react.md`** into one portfolio-ready project built with **Vite + React 19 + React Router v8**:

### Requirements
1. **Home Page (`/`):** Responsive CSS Grid of product cards fetched from an API (or a local JSON file) with search input and category filter.
2. **Product Detail Page (`/products/:id`):** Dynamic route displaying description, image (`alt` text!), price, and **Add to Cart** button.
3. **Cart Page (`/cart`):** Shared cart state via `useContext` + `useLocalStorage` custom hook. Allow increasing/decreasing quantity, removing items, and show the total using `.reduce()`.
4. **Navbar:** Live cart item badge count + Light/Dark theme toggle.
5. **Quality Checklist:**
   - Semantic HTML (`<header>`, `<nav>`, `<main>`, `<article>`)
   - Mobile-first responsive CSS
   - Loading & error states on API fetch
   - Zero console warnings (unique `key` props everywhere!)
   - `npm run build` succeeds with zero errors

```mermaid
flowchart TD
    App["App (CartProvider + ThemeProvider + BrowserRouter)"] --> Nav["Navbar (Links + Cart Badge + Theme Toggle)"]
    App --> Home["/ : Product Grid + Search"]
    App --> Detail["/products/:id : Detail + Add to Cart"]
    App --> Cart["/cart : Qty Controls + Total (reduce)"]
```

Congratulations—once you build this capstone, you have gone from **zero programming** to building complete, modern **React** web applications! 🎉
