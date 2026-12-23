# 03 — JavaScript (Interactivity & Logic)

HTML gives a webpage **structure**. CSS gives it **style**. **JavaScript** (often shortened to **JS**) gives it a **brain**—it handles clicks, validates forms, calculates shopping cart totals, fetches live data from servers, and updates the page without reloading.

**Navigation:** [← 02-css.md](./02-css.md) | [Course Home](./README.md) | [Next: 04-react.md →](./04-react.md)

> [!NOTE]
> **Testing note:** Pure JavaScript examples (Variables through `map/filter/reduce` and Error Handling) were verified locally with **Node.js `v24.2.0`**. Browser-only examples (`DOM`, `Events`, `fetch` UI, `<script type="module">`, and the Todo List mini project) were **not** executed in a headless browser—run them with **Live Server** and inspect the **Console** tab in DevTools (`F12` / `Cmd+Option+I`).

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Setup: Running Your First JavaScript](#2-setup-running-your-first-javascript)
3. [Learning Objectives](#3-learning-objectives)
4. [Core Concepts (Easiest to Hardest)](#4-core-concepts-easiest-to-hardest)
   - [4.1 Variables (`const`, `let`, why not `var`)](#41-variables-const-let-why-not-var)
   - [4.2 Data Types](#42-data-types)
   - [4.3 Operators](#43-operators)
   - [4.4 Conditions (`if`/`else`, ternary, `switch`)](#44-conditions-ifelse-ternary-switch)
   - [4.5 Loops (`for`, `while`, `for...of`)](#45-loops-for-while-forof)
   - [4.6 Functions](#46-functions)
   - [4.7 Scope](#47-scope)
   - [4.8 Arrays](#48-arrays)
   - [4.9 Objects](#49-objects)
   - [4.10 Modern JS Syntax (Template Literals, Arrow Functions, Destructuring, Spread)](#410-modern-js-syntax-template-literals-arrow-functions-destructuring-spread)
   - [4.11 Array Methods (`map`, `filter`, `reduce`)](#411-array-methods-map-filter-reduce)
   - [4.12 The DOM (Document Object Model)](#412-the-dom-document-object-model)
   - [4.13 Events](#413-events)
   - [4.14 Promises & `async`/`await`](#414-promises--asyncawait)
   - [4.15 `fetch` & JSON APIs](#415-fetch--json-apis)
   - [4.16 Modules (`import` / `export`)](#416-modules-import--export)
   - [4.17 Error Handling (`try` / `catch` / `finally`)](#417-error-handling-try--catch--finally)
5. [Mini Project: Interactive Todo List App](#5-mini-project-interactive-todo-list-app)
6. [Troubleshooting for JavaScript](#6-troubleshooting-for-javascript)
7. [Key Words, Cheat Sheet & 10 Interview Questions](#7-key-words-cheat-sheet--10-interview-questions)

---

## 1. Introduction

- **What it is:** **JavaScript** is a real **programming language** that runs in every web browser and on computers/servers via **Node.js**.
- **Why it exists:** HTML and CSS are static—they cannot react when a user clicks a button, add two prices together, or load live weather data. JavaScript makes pages dynamic and interactive.
- **Where it is used:** Websites, web apps (React, Angular, Vue), mobile apps, backend APIs (Node.js), and automation tools.

---

## 2. Setup: Running Your First JavaScript

You can run JavaScript in **two** easy ways:

### Option A: In the Terminal with Node.js (Great for pure logic)
1. Inside `web-learning`, create a folder named `03-javascript-practice`.
2. Create a file named **`hello.js`**:
   ```js
   console.log("Hello from JavaScript!");
   ```
3. In your terminal inside `03-javascript-practice`, run:
   ```bash
   node hello.js
   ```
4. **Expected output:** `Hello from JavaScript!`

### Option B: Inside an HTML Page (Needed for DOM & Events)
Create **`index.html`** next to **`script.js`**:
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>JS Practice</title>
  </head>
  <body>
    <h1>Open DevTools Console!</h1>
    <script src="./script.js"></script>
  </body>
</html>
```
Open `index.html` with **Live Server**, press `F12` (`Cmd+Option+I` on macOS), and click the **Console** tab.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Code | Meaning |
| --- | --- |
| `console.log("Hello from JavaScript!");` | Prints a message to the terminal or browser DevTools Console so you can inspect values. |
| `<script src="./script.js"></script>` | Loads and runs your JS file. Putting it at the bottom of `<body>` ensures HTML elements already exist before JS tries to find them. |

</details>

---

## 3. Learning Objectives

By the end of this file, you will be able to:
- Store and work with data using variables, types, operators, arrays, and objects.
- Control program flow with conditions, loops, functions, and scope.
- Write clean modern JavaScript (template literals, arrow functions, destructuring, spread, `map`/`filter`/`reduce`).
- Read and update HTML elements with the **DOM** and respond to user **events**.
- Fetch data from APIs with Promises, `async`/`await`, `fetch`, and handle errors safely with `try`/`catch`.
- Split code cleanly using ES modules (`import`/`export`).

---

## 4. Core Concepts (Easiest to Hardest)

### 4.1 Variables (`const`, `let`, why not `var`)

- **Simple explanation:** A **variable** is a named container that stores a value in memory so you can reuse it later.
  - `const` (**constant**): value **cannot** be reassigned. **Use `const` by default!**
  - `let`: value **can** be changed later (like a score or counter).
  - `var`: old JavaScript keyword with confusing scoping bugs. **Avoid `var` in modern code.**
- **Real-world analogy:** Labeled storage jars. A `const` jar has a **glued lid**; a `let` jar has a **removable lid** so you can refill it.
- **Diagram:**

```mermaid
flowchart LR
    C["const siteName = 'DevNotes'"] --> Locked["Locked label (cannot reassign)"]
    L["let score = 10"] --> Open["Changeable label (score = 15 OK)"]
```

- **Runnable code example (verified with Node):**

```js
const siteName = "DevNotes";
let score = 10;
score = score + 5;

console.log(siteName, score);
```

- **Expected output:**
```text
DevNotes 15
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Word / Symbol | What It Means |
| --- | --- | --- |
| `const siteName = "DevNotes";` | `const` | Declares a variable that cannot be reassigned. |
| | `siteName` | Variable name (uses **camelCase** — first word lowercase, next word capitalized). |
| | `=` | **Assignment** operator (means "store this value inside", NOT math equals). |
| | `"DevNotes"` | Text value (called a **string**, wrapped in quotes). |
| `let score = 10;` | `let` | Declares a variable we plan to change later. |
| `score = score + 5;` | — | Takes current `score` (`10`), adds `5`, stores `15` back into `score`. |
| `console.log(siteName, score);` | — | Prints both values separated by a space. |

</details>

- **Real-world use:** Storing the user's name on a **profile card** (`const`) and the item count in a **shopping cart** (`let`).
- **Common mistakes & fixes:**
  - *Mistake:* Reassigning a `const` variable (`siteName = "Other"` → `TypeError`). → *Fix:* Change `const` to `let` if the value needs to change.

---

### 4.2 Data Types

- **Simple explanation:** Every value has a **type**:
  - `string`: text in quotes (`"Alex"`, `'hi'`)
  - `number`: integers and decimals (`42`, `3.14`)
  - `boolean`: only `true` or `false`
  - `undefined`: declared, but no value assigned yet
  - `null`: intentionally empty ("nothing here on purpose")
  - Check any value's type with `typeof`.
- **Real-world analogy:** Different containers: text goes in a **notebook** (`string`), counts go in a **tally counter** (`number`), light switch is **on/off** (`boolean`).
- **Diagram:**

```mermaid
flowchart TD
    T["JS Primitive Types"] --> S["string ('hello')"]
    T --> N["number (42, 9.99)"]
    T --> B["boolean (true / false)"]
    T --> U["undefined (not assigned yet)"]
    T --> NL["null (intentionally empty)"]
```

- **Runnable code example (verified with Node):**

```js
const firstName = "Alex";
const age = 22;
const isIntern = true;
let nickname;
const middleName = null;

console.log(typeof firstName, typeof age, typeof isIntern, typeof nickname);
```

- **Expected output:**
```text
string number boolean undefined
```
*(Fun JS quirk: `typeof null` famously returns `"object"` due to a bug from 1995!)*

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `const firstName = "Alex";` | String value. |
| `const age = 22;` | Number value (no quotes around numbers!). |
| `const isIntern = true;` | Boolean value (`true` or `false`, no quotes). |
| `let nickname;` | Declared without `=`, so its value is `undefined`. |
| `const middleName = null;` | Explicitly set to empty (`null`). |
| `typeof ...` | Operator that returns the type name as a string. |

</details>

- **Real-world use:** Checking `isLoggedIn` (`boolean`) on a **login form**, storing prices (`number`) in a **shopping cart**.
- **Common mistakes & fixes:**
  - *Mistake:* Wrapping numbers in quotes: `"10" + "5"` produces `"105"` (text joining) instead of `15`! → *Fix:* Keep numbers without quotes.

---

### 4.3 Operators

- **Simple explanation:** **Operators** do math, compare values, and combine conditions:
  - Math: `+`, `-`, `*`, `/`, `%` (remainder)
  - Comparison: `===` (**strict equals** — checks value AND type!), `!==`, `>`, `<`, `>=`, `<=`
  - Logical: `&&` (AND — both true), `||` (OR — at least one true), `!` (NOT — flips true/false)
- **Real-world analogy:** `===` is a **strict bouncer** checking both your name AND ID type. `==` is a sloppy bouncer who thinks `"5"` equals `5`. **Always use `===` and `!==`.**
- **Diagram:**

```mermaid
flowchart LR
    A["5 === 5"] -->|Same value & type| T1["true"]
    B["5 === '5'"] -->|number vs string| F1["false"]
    C["true && false"] -->|Both must be true| F2["false"]
    D["true || false"] -->|One is enough| T2["true"]
```

- **Runnable code example (verified with Node):**

```js
console.log(5 === 5);
console.log(5 === "5");
console.log(true && false);
console.log(true || false);
console.log(!true);
```

- **Expected output:**
```text
true
false
false
true
false
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Expression | Meaning |
| --- | --- |
| `5 === 5` | Both are number `5` → `true`. |
| `5 === "5"` | Number `5` vs string `"5"` → `false`. |
| `true && false` | AND requires **both** sides true → `false`. |
| `true || false` | OR requires **either** side true → `true`. |
| `!true` | NOT flips `true` to `false`. |

</details>

- **Real-world use:** Checking `email !== "" && password.length >= 6` on a **login form**.
- **Common mistakes & fixes:**
  - *Mistake:* Using `=` (assignment) inside an `if` instead of `===` (comparison). → *Fix:* Always use `===` to compare.

---

### 4.4 Conditions (`if`/`else`, ternary, `switch`)

- **Simple explanation:** Conditions let your code **make decisions** based on `true`/`false`.
- **Real-world analogy:** A **fork in the road**: "If it is raining, take an umbrella; otherwise, wear sunglasses."
- **Diagram:**

```mermaid
flowchart TD
    Start["age = 20"] --> Check{"age >= 18?"}
    Check -->|true| Yes["'Allowed'"]
    Check -->|false| No["'Too young'"]
```

- **Runnable code example (verified with Node):**

```js
const age = 20;

if (age >= 18) {
  console.log("Welcome in!");
} else {
  console.log("Sorry, come back later.");
}

// Short one-line version (ternary operator)
const status = age >= 18 ? "Allowed" : "Too young";
console.log(status);
```

- **Expected output:**
```text
Welcome in!
Allowed
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `if (age >= 18) {` | Tests condition inside `( )`. If `true`, runs code inside `{ }`. |
| `} else {` | Runs when the `if` condition is `false`. |
| `age >= 18 ? "Allowed" : "Too young"` | **Ternary operator**: `condition ? valueIfTrue : valueIfFalse`. Very popular in React! |

</details>

- **Real-world use:** Showing "In Stock" vs "Sold Out" in a **shopping cart**, or "Login Failed" on a **login form**.
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting braces `{ }` or accidentally adding `;` right after `if (condition);`. → *Fix:* Never put a semicolon between `)` and `{`.

---

### 4.5 Loops (`for`, `while`, `for...of`)

- **Simple explanation:** A **loop** repeats a block of code multiple times without copying and pasting.
  - `for`: repeat a known number of times.
  - `for...of`: cleanly loop through every item in a list (array).
  - `while`: repeat while a condition stays `true`.
- **Real-world analogy:** Handing out flyers to **every person in a line**, one by one, until the line ends.
- **Diagram:**

```mermaid
flowchart TD
    Start["i = 1"] --> Cond{"i <= 3?"}
    Cond -->|Yes| Run["Add i to list"]
    Run --> Inc["i = i + 1 (i++)"]
    Inc --> Cond
    Cond -->|No| Done["Loop finishes"]
```

- **Runnable code example (verified with Node):**

```js
for (let i = 1; i <= 3; i++) {
  console.log("Count:", i);
}

const fruits = ["Apple", "Banana", "Mango"];
for (const fruit of fruits) {
  console.log("Fruit:", fruit);
}
```

- **Expected output:**
```text
Count: 1
Count: 2
Count: 3
Fruit: Apple
Fruit: Banana
Fruit: Mango
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `let i = 1;` | Start counter `i` at `1`. |
| `i <= 3;` | Keep looping as long as `i` is `3` or less. |
| `i++` | Increase `i` by `1` after each loop turn. |
| `for (const fruit of fruits)` | Visits each item in `fruits` one by one and calls it `fruit`. |

</details>

- **Real-world use:** Looping through every task in a **todo list** or every item price in a **shopping cart**.
- **Common mistakes & fixes:**
  - *Mistake:* **Infinite loop** (forgetting `i++` so `i <= 3` is always true—freezes the browser!). → *Fix:* Always make sure the loop moves toward its stop condition.

---

### 4.6 Functions

- **Simple explanation:** A **function** is a reusable recipe of code. You give it **parameters** (inputs), it does work, and optionally gives back a result using **`return`**.
- **Real-world analogy:** A **blender**. You put in ingredients (parameters like `"Mango"`), press blend (call the function), and get a smoothie (`return` value).
- **Diagram:**

```mermaid
flowchart LR
    In["Input: 'Priya'"] --> Fn["function greet(name)"] --> Out["Output (return): 'Hello, Priya!'"]
```

- **Runnable code example (verified with Node):**

```js
function greet(name) {
  return "Hello, " + name + "!";
}

const message = greet("Priya");
console.log(message);
```

- **Expected output:**
```text
Hello, Priya!
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `function greet(name)` | Defines a function named `greet` expecting 1 input parameter called `name`. |
| `return "Hello, " + name + "!";` | Sends the resulting string **back** to whoever called `greet(...)` and stops the function. |
| `greet("Priya")` | **Calls** (runs) the function, passing `"Priya"` as the **argument**. |
| `const message = ...` | Saves the returned result into `message`. |

</details>

- **Real-world use:** `calculateTotal(cartItems)` in a **shopping cart**, `validateEmail(email)` in a **login form**.
- **Common mistakes & fixes:**
  - *Mistake:* Using `console.log()` instead of `return` inside a function, then wondering why `const x = greet("Priya")` is `undefined`. → *Fix:* If you need the result elsewhere, use `return`.

---

### 4.7 Scope

- **Simple explanation:** **Scope** is the rule for *where* a variable is visible and usable.
  - **Global scope:** Declared outside functions/blocks—visible everywhere.
  - **Block / Function scope:** Declared with `let`/`const` inside `{ ... }`—only visible **inside** those braces.
- **Real-world analogy:** **Rooms with one-way windows**. Inside a bedroom (local scope), you can see outside to the hallway (global scope), but someone in the hallway cannot reach inside your locked bedroom drawer.
- **Diagram (Scope Chain):**

```mermaid
flowchart TD
    Global["Global Scope: const appName = 'Todo'"] --> Fn["Function Scope: const task = 'Study'"]
    Fn --> Block["Block Scope: const step = 1"]
```

- **Runnable code example:**

```js
const appName = "Todo"; // Global scope

function showApp() {
  const user = "Sam"; // Local scope (only inside showApp)
  console.log(appName, "-", user);
}

showApp();
// console.log(user); // ERROR! user is not defined outside showApp
```

- **Expected output:**
```text
Todo - Sam
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `const appName = "Todo";` | Created outside all functions → accessible inside `showApp()`. |
| `const user = "Sam";` | Created inside `showApp()` → exists only inside its `{ }`. |
| `// console.log(user);` | Uncommenting this throws `ReferenceError: user is not defined`. |

</details>

- **Real-world use:** Keeps variables in one feature from accidentally overwriting variables in another feature.
- **Common mistakes & fixes:**
  - *Mistake:* Trying to read a variable outside the `if` or `function` where it was created. → *Fix:* Declare it in the outer scope (or `return` it from the function).

---

### 4.8 Arrays

- **Simple explanation:** An **array** stores an **ordered list** of values inside square brackets `[ ]`. Positions (**indexes**) start at **`0`**, not `1`!
- **Real-world analogy:** A **numbered row of lockers** starting at Locker `0`.
- **Diagram:**

```mermaid
flowchart LR
    I0["Index 0: 'Book'"] --- I1["Index 1: 'Pen'"] --- I2["Index 2: 'Notebook'"]
```

- **Runnable code example (verified with Node):**

```js
const cart = ["Book", "Pen"];
cart.push("Notebook"); // adds to end

console.log(cart[0]);      // first item
console.log(cart.length);  // how many items
console.log(cart.includes("Pen"));
```

- **Expected output:**
```text
Book
3
true
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Code | Meaning |
| --- | --- |
| `["Book", "Pen"]` | Array with 2 string items (indexes `0` and `1`). |
| `cart.push("Notebook")` | Adds `"Notebook"` to the end of the array (at index `2`). |
| `cart[0]` | Reads the **first** item (`"Book"`). |
| `cart.length` | Gives total number of items (`3`). |
| `cart.includes("Pen")` | Returns `true` if `"Pen"` is inside the array. |

</details>

- **Real-world use:** Items in a **shopping cart**, tasks in a **todo list**, list of users from an API.
- **Common mistakes & fixes:**
  - *Mistake:* Writing `cart[1]` expecting the first item. → *Fix:* Arrays are **0-indexed**! First item is `cart[0]`, last is `cart[cart.length - 1]`.

---

### 4.9 Objects

- **Simple explanation:** An **object** groups related details together as **`key: value`** pairs inside curly braces `{ }`. Read values with **dot notation** (`user.name`) or **bracket notation** (`user["role"]`).
- **Real-world analogy:** A **contact card** on your phone: Name: Alex, Role: Intern, Age: 22.
- **Diagram:**

```mermaid
flowchart TD
    User["user Object"] --> N["name: 'Alex'"]
    User --> R["role: 'Intern'"]
    User --> A["age: 22"]
```

- **Runnable code example (verified with Node):**

```js
const user = {
  name: "Alex",
  role: "Intern",
  age: 22,
};

console.log(user.name);
console.log(user["role"]);
```

- **Expected output:**
```text
Alex
Intern
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `const user = { ... };` | Creates an object named `user`. |
| `name: "Alex",` | Property **key** (`name`) mapped to **value** (`"Alex"`). Pairs are separated by commas. |
| `user.name` | Dot notation — cleanest way to read a known property. |
| `user["role"]` | Bracket notation — useful when the key name is stored in a variable or has spaces. |

</details>

- **Real-world use:** User data on a **profile card**, product details in a **shopping cart**, every task object in a **todo list**.
- **Common mistakes & fixes:**
  - *Mistake:* Reading `user.firstName` when the key is `name` → returns `undefined`. → *Fix:* Check exact spelling and capitalization of property keys.

---

### 4.10 Modern JS Syntax (Template Literals, Arrow Functions, Destructuring, Spread)

These four features are used **everywhere in React**. Learning them now makes [04-react.md](./04-react.md) much easier!

- **Simple explanation:**
  - **Template literals:** Backticks `` ` `` let you insert variables using `${variable}`.
  - **Arrow functions:** Shorter function syntax: `(a, b) => a + b`.
  - **Destructuring:** Unpacks values from objects/arrays into variables quickly.
  - **Spread (`...`):** Copies or merges arrays/objects without mutating the original.
- **Real-world analogy:** Modern shortcuts—like unpacking a suitcase straight onto shelves (destructuring) or photocopying a recipe before writing notes on it (spread).
- **Diagram:**

```mermaid
flowchart LR
    Old["const copy = cart (same box!)"] --> Danger["Editing copy mutates cart"]
    New["const copy = [...cart] (spread)"] --> Safe["Fresh copy, original safe!"]
```

- **Runnable code example (verified with Node):**

```js
// 1. Arrow function
const add = (a, b) => a + b;

// 2. Destructuring
const user = { name: "Alex", role: "Intern" };
const { name, role } = user;

// 3. Template literal
console.log(`${name} is an ${role}`);
console.log(add(3, 4));

// 4. Spread (copy + add without mutating original)
const cart = ["Book", "Pen"];
const newCart = [...cart, "Eraser"];
console.log(cart.length, newCart.length);
```

- **Expected output:**
```text
Alex is an Intern
7
2 3
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `const add = (a, b) => a + b;` | Arrow function taking `a, b` and automatically returning `a + b` (no `{}` or `return` needed for one expression). |
| `const { name, role } = user;` | Extracts `user.name` into `name` and `user.role` into `role`. |
| `` `${name} is an ${role}` `` | Backticks (`` ` ``, top-left key below Esc) interpolate variables inside `${ }`. |
| `[...cart, "Eraser"]` | Copies every item from `cart` into a **brand-new array**, then adds `"Eraser"` at the end. |

</details>

- **Real-world use:** Used on almost every line of a React component (props destructuring, immutable state updates with `...`, dynamic strings).
- **Common mistakes & fixes:**
  - *Mistake:* Using regular single quotes `'${name}'` instead of backticks `` `${name}` ``. → *Fix:* Interpolation `${ }` **only** works inside backticks.

---

### 4.11 Array Methods (`map`, `filter`, `reduce`)

- **Simple explanation:** Three powerful, clean alternatives to writing manual `for` loops (none of them mutate the original array!):
  - **`map`:** **Transforms** every item (returns new array of the **same length**).
  - **`filter`:** **Keeps** only items matching a condition (returns shorter or equal array).
  - **`reduce`:** **Combines** all items into **one single value** (like a total price).
- **Real-world analogy:** An assembly line: `map` paints every car red, `filter` keeps only electric cars, `reduce` adds up the total cost of all cars.
- **Diagram:**

```mermaid
flowchart LR
    Arr["[100, 250, 50, 400]"] --> Map["map (x2) -> [200, 500, 100, 800]"]
    Arr --> Filter["filter (>=200) -> [250, 400]"]
    Arr --> Reduce["reduce (sum) -> 800"]
```

- **Runnable code example (verified with Node):**

```js
const prices = [100, 250, 50, 400];

const doubled = prices.map((price) => price * 2);
const expensive = prices.filter((price) => price >= 200);
const total = prices.reduce((sum, price) => sum + price, 0);

console.log(doubled);
console.log(expensive);
console.log(total);
```

- **Expected output:**
```text
[ 200, 500, 100, 800 ]
[ 250, 400 ]
800
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Method | Callback & Arguments | What It Returns |
| --- | --- | --- |
| `prices.map((price) => price * 2)` | Runs on each `price`, doubles it. | New array `[200, 500, 100, 800]`. |
| `prices.filter((price) => price >= 200)` | Keeps items where condition is `true`. | New array `[250, 400]`. |
| `prices.reduce((sum, price) => sum + price, 0)` | Starts `sum` at `0`; adds each `price` to `sum`. | Single number `800`. |

</details>

- **Real-world use:** Rendering **todo list** items in React (`map`), searching/filtering products (`filter`), calculating **shopping cart** subtotal (`reduce`).
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting `return` inside `{ }` braces of an arrow function: `prices.map((p) => { p * 2 })` returns `[undefined, ...]`. → *Fix:* Either omit `{ }` or explicitly write `return p * 2;`.

---

### 4.12 The DOM (Document Object Model)

- **Simple explanation:** When a browser loads HTML, it builds a live tree of objects called the **DOM**. JavaScript uses `document` to **find**, **change**, **create**, or **remove** elements on the page.
- **Real-world analogy:** HTML is the **blueprint**. The DOM is the **actual built house** that JavaScript can repaint or rearrange live while you watch.
- **Diagram:**

```mermaid
flowchart TD
    Doc["document"] --> Body["body"]
    Body --> H1["h1#title ('Old Title')"]
    Body --> Btn["button#btn ('Change')"]
```

- **Runnable code example (Browser — run via Live Server):**

```html
<h1 id="title">Old Title</h1>
<script>
  const titleEl = document.querySelector("#title");
  titleEl.textContent = "Updated by JavaScript!";
  titleEl.style.color = "#2563eb";
</script>
```

- **Expected output:** The heading instantly changes to blue text reading **Updated by JavaScript!**

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `document.querySelector("#title")` | Uses CSS selector syntax (`#id`, `.class`, `tag`) to grab the **first** matching element. |
| `titleEl.textContent = "..."` | Safely replaces the element's text (never parses raw HTML, avoiding XSS security risks!). |
| `titleEl.style.color = "#2563eb";` | Changes the inline CSS color (notice CSS `background-color` becomes JS camelCase `backgroundColor`). |

</details>

- **Real-world use:** Updating the badge count in a **shopping cart**, showing error messages below a **login form**.
- **Common mistakes & fixes:**
  - *Mistake:* `Cannot set properties of null` because the `<script>` ran in `<head>` before the HTML existed. → *Fix:* Put `<script>` at the bottom of `<body>` (or add `defer`).

---

### 4.13 Events

- **Simple explanation:** An **event** is something that happens on the page—a `click`, typing (`input`), or form `submit`. Use `addEventListener("event", callback)` to react when it happens.
  - **Event bubbling:** When you click a button inside a `<div>`, the event triggers on the button first, then "bubbles up" to parent elements.
- **Real-world analogy:** A **doorbell**. You attach a chime listener to the button—nothing runs until someone actually presses it.
- **Diagram (Event Bubbling Flow):**

```mermaid
flowchart BT
    Btn["1. Click on button"] --> Div["2. Bubbles to parent div"]
    Div --> Body["3. Bubbles to body"]
    Body --> Doc["4. Bubbles to document"]
```

- **Runnable code example (Browser — run via Live Server):**

```html
<button id="count-btn">Clicks: 0</button>
<script>
  let count = 0;
  const btn = document.querySelector("#count-btn");

  btn.addEventListener("click", () => {
    count++;
    btn.textContent = `Clicks: ${count}`;
  });
</script>
```

- **Expected output:** Every click updates the button text: `Clicks: 1`, `Clicks: 2`, `Clicks: 3`...

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `let count = 0;` | Keeps track of click count. |
| `btn.addEventListener("click", () => { ... });` | Waits for a `"click"` event on `btn`, then runs the arrow function. |
| `count++;` | Adds 1 to `count`. |
| `` btn.textContent = `Clicks: ${count}`; `` | Updates the visible button text. |

</details>

- **Real-world use:** Every button click, **login form** submit (`event.preventDefault()` stops page reload!), **todo list** delete button.
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting `event.preventDefault()` on a `<form>` `submit` listener—page refreshes and wipes everything! → *Fix:* Call `event.preventDefault()` first inside the submit handler.

---

### 4.14 Promises & `async`/`await`

- **Simple explanation:** Some tasks take time (like fetching data from a server). JavaScript does **not** freeze the whole page while waiting—instead it uses a **Promise** (a placeholder for a future result with 3 states: *pending*, *fulfilled*, *rejected*). **`async`/`await`** lets you write async code cleanly like step-by-step instructions.
- **Real-world analogy:** Ordering coffee at a cafe. You get a **receipt number (Promise)**. You can sit and check your phone while they brew it; when your number is called (`await` resolves), you pick up the coffee.
- **Diagram:**

```mermaid
flowchart LR
    P["Pending (Waiting...)"] -->|Success| F["Fulfilled (Got data!)"]
    P -->|Failure| R["Rejected (Error)"]
```

- **Runnable code example (verified concept in Node/browser):**

```js
function wait(ms) {
  return new Promise((resolve) => setTimeout(resolve, ms));
}

async function runDemo() {
  console.log("1. Ordering coffee...");
  await wait(500); // pauses ONLY this async function for 0.5 seconds
  console.log("2. Coffee is ready!");
}

runDemo();
```

- **Expected output:** Prints `1. Ordering coffee...`, waits half a second, then prints `2. Coffee is ready!`

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `new Promise((resolve) => ...)` | Creates a Promise that completes when `resolve()` is called. |
| `setTimeout(resolve, ms)` | Built-in timer calling `resolve` after `ms` milliseconds. |
| `async function runDemo()` | Marks the function as asynchronous so we can use `await` inside it. |
| `await wait(500);` | Pauses inside `runDemo()` until the Promise finishes. |

</details>

- **Real-world use:** Loading user profiles, checking login credentials, saving **todo list** items to a database.
- **Common mistakes & fixes:**
  - *Mistake:* Using `await` inside a normal function (missing `async` keyword). → *Fix:* Add `async` before `function` or the arrow `async () => { ... }`.

---

### 4.15 `fetch` & JSON APIs

- **Simple explanation:** **`fetch()`** requests data over the internet from an **API** (a server URL that sends back **JSON**—JavaScript-like text data). Notice you `await` **twice**: once for the server response, once to read `.json()`.
- **Real-world analogy:** Asking a **waiter** (`fetch`) for the menu from the kitchen (server). First the waiter brings the response (`response`), then you open and read it (`response.json()`).
- **Diagram:**

```mermaid
sequenceDiagram
    participant JS as Your JS Code
    participant API as Web API Server
    JS->>API: fetch(url)
    API-->>JS: HTTP Response (check response.ok!)
    JS->>JS: await response.json()
    JS->>JS: Display data on screen
```

- **Runnable code example (requires internet access):**

```js
async function loadTodo() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/todos/1");
    if (!response.ok) {
      throw new Error(`HTTP error: ${response.status}`);
    }
    const todo = await response.json();
    console.log(todo.title);
  } catch (error) {
    console.log("Failed to load:", error.message);
  }
}

loadTodo();
```

- **Expected output:** Logs the title of todo #1 (e.g., `"delectus aut autem"`) when online; logs `"Failed to load: ..."` if offline.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `await fetch(url)` | Sends a GET HTTP request and waits for the response. |
| `if (!response.ok)` | **`fetch` does NOT throw on 404/500!** You must check `response.ok` manually. |
| `await response.json()` | Converts the JSON text body into a real JS object. |
| `catch (error)` | Catches network failures or thrown errors gracefully. |

</details>

- **Real-world use:** Loading products in a **shopping cart**, loading posts on a dashboard.
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting `await` before `response.json()` (prints `Promise { <pending> }`). → *Fix:* Always `await response.json()`.

---

### 4.16 Modules (`import` / `export`)

- **Simple explanation:** **Modules** let you split big code into small, organized files. One file **`export`**s a function/value; another file **`import`**s it.
- **Real-world analogy:** Storing tools in separate labeled drawers (Math drawer, API drawer) and grabbing only the one you need.
- **Diagram:**

```mermaid
flowchart LR
    Math["math.js (export const add)"] -->|"import { add } from './math.js'"| App["app.js"]
```

- **Runnable code example (Browser: `<script type="module" src="./app.js"></script>`):**

**`math.js`:**
```js
export const add = (a, b) => a + b;
```

**`app.js`:**
```js
import { add } from "./math.js";
console.log(add(5, 7));
```

- **Expected output:** `12`

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Code | Meaning |
| --- | --- |
| `export const add = ...` | Shares `add` so other files can import it (**named export**). |
| `import { add } from "./math.js";` | Imports `add` from the sibling file `./math.js`. |

</details>

- **Real-world use:** **Every React app** uses `import` and `export` to connect components.
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting `type="module"` on `<script>` in plain HTML, or missing `.js` extension in browser imports. → *Fix:* Use `<script type="module">` and include `.js` in vanilla browser ES modules.

---

### 4.17 Error Handling (`try` / `catch` / `finally`)

- **Simple explanation:** Wrap risky code (like parsing JSON or calling an API) in **`try`**. If it crashes, **`catch (error)`** handles it politely instead of crashing the whole app. **`finally`** always runs afterward (great for hiding a loading spinner).
- **Real-world analogy:** A **safety net** beneath a trapeze artist. If they slip (`try` throws), the net (`catch`) catches them safely.
- **Diagram:**

```mermaid
flowchart TD
    Try["try { risky code }"] -->|No error| Fin["finally { cleanup }"]
    Try -->|Error thrown!| Catch["catch (err) { show friendly message }"]
    Catch --> Fin
```

- **Runnable code example (verified with Node):**

```js
try {
  const data = JSON.parse("not valid json");
  console.log(data);
} catch (error) {
  console.log("Oops:", error.name);
} finally {
  console.log("Done checking.");
}
```

- **Expected output:**
```text
Oops: SyntaxError
Done checking.
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Block | Meaning |
| --- | --- |
| `try { ... }` | Code that might throw an error. |
| `JSON.parse("not valid json")` | Fails with a `SyntaxError` because the text is not valid JSON. |
| `catch (error) { ... }` | Receives the error object (`error.name`, `error.message`). |
| `finally { ... }` | Runs every time, whether `try` succeeded or failed. |

</details>

- **Real-world use:** Showing "Could not load cart, please retry" instead of a broken white screen.
- **Common mistakes & fixes:**
  - *Mistake:* Writing an empty `catch (e) {}` that silently hides bugs! → *Fix:* Always log or show a helpful message inside `catch`.

---

## 5. Mini Project: Interactive Todo List App

Inside `03-javascript-practice`, create **`todo.html`** and **`todo.js`**, then open `todo.html` with **Live Server**. This mini project combines **arrays, objects, loops/`map`/`filter`, DOM, events, `localStorage`, and CSS classes**!

**`todo.html`:**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Todo List App</title>
    <style>
      body { font-family: system-ui, sans-serif; max-width: 480px; margin: 2rem auto; padding: 0 1rem; }
      form { display: flex; gap: 0.5rem; margin-bottom: 1rem; }
      input { flex: 1; padding: 0.5rem; }
      ul { list-style: none; padding: 0; }
      li { display: flex; justify-content: space-between; align-items: center; padding: 0.5rem; border-bottom: 1px solid #e2e8f0; }
      .done { text-decoration: line-through; color: #64748b; }
      .error { color: #dc2626; font-size: 0.9rem; }
    </style>
  </head>
  <body>
    <h1>My Todo List</h1>
    <form id="todo-form">
      <input id="todo-input" type="text" placeholder="Add a new task..." />
      <button type="submit">Add</button>
    </form>
    <p id="error-msg" class="error"></p>
    <ul id="todo-list"></ul>
    <script src="./todo.js"></script>
  </body>
</html>
```

**`todo.js`:**
```js
const form = document.querySelector("#todo-form");
const input = document.querySelector("#todo-input");
const list = document.querySelector("#todo-list");
const errorMsg = document.querySelector("#error-msg");

let todos = JSON.parse(localStorage.getItem("todos")) || [];

function saveAndRender() {
  localStorage.setItem("todos", JSON.stringify(todos));
  renderTodos();
}

function renderTodos() {
  list.innerHTML = "";
  for (const todo of todos) {
    const li = document.createElement("li");

    const label = document.createElement("span");
    label.textContent = todo.text;
    if (todo.done) label.classList.add("done");
    label.addEventListener("click", () => {
      todos = todos.map((t) =>
        t.id === todo.id ? { ...t, done: !t.done } : t
      );
      saveAndRender();
    });

    const delBtn = document.createElement("button");
    delBtn.textContent = "Delete";
    delBtn.addEventListener("click", () => {
      todos = todos.filter((t) => t.id !== todo.id);
      saveAndRender();
    });

    li.append(label, delBtn);
    list.appendChild(li);
  }
}

form.addEventListener("submit", (event) => {
  event.preventDefault();
  const text = input.value.trim();
  if (text === "") {
    errorMsg.textContent = "Please enter a task first.";
    return;
  }
  errorMsg.textContent = "";
  todos = [...todos, { id: Date.now(), text, done: false }];
  input.value = "";
  saveAndRender();
});

renderTodos();
```

**Test it:** Add a task, click the text to cross it out, refresh the browser (it stays saved in `localStorage`!), try submitting empty text, and click **Delete**.

---

## 6. Troubleshooting for JavaScript

| Error / Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `ReferenceError: x is not defined` | Typo in variable name or using it outside its scope. | Check spelling and make sure it is declared in an accessible scope. |
| `TypeError: Cannot read properties of undefined` | Trying to read `.name` on a missing object or empty array item. | Log the variable first with `console.log()` to inspect its shape. |
| `Promise { <pending> }` printed | Forgot `await` or `.then()`. | Add `await` inside an `async` function. |
| Page refreshes on form submit | Forgot `event.preventDefault()`. | Put `event.preventDefault();` at the top of your `submit` handler. |
| `SyntaxError: Unexpected token` | Missing `}`, `)`, `,`, or quote. | Look at the exact line number in the error message (and the line just above it). |

For more help, see [05-troubleshooting.md](./05-troubleshooting.md).

---

## 7. Key Words, Cheat Sheet & 10 Interview Questions

### Key Words
- **Variable (`const`/`let`)** — Named storage box for a value.
- **Strict Equality (`===`)** — Compares both value AND data type.
- **Scope** — Where a variable can be accessed.
- **Array / Object** — Ordered list (`[]`) vs key-value record (`{}`).
- **Destructuring / Spread (`...`)** — Unpacking values vs copying/merging immutably.
- **DOM** — Live tree of HTML elements controlled by JS.
- **Event** — User action (`click`, `input`, `submit`).
- **Promise / `async`/`await`** — Clean handling for operations that finish later.

### Quick-Revision Cheat Sheet
```js
const x = 1; let y = 2;
const add = (a, b) => a + b;
const { name } = user;
const copy = [...arr, item];
arr.map((x) => x * 2);
arr.filter((x) => x > 10);
arr.reduce((sum, x) => sum + x, 0);
el.addEventListener("click", (e) => { e.preventDefault(); });
const res = await fetch(url); const data = await res.json();
```

### 10 Interview Questions with Answers

1. **What is the difference between `const`, `let`, and `var`?**
   *Answer:* `const` cannot be reassigned and is block-scoped. `let` can be reassigned and is block-scoped. `var` is older, function-scoped, and prone to hoisting bugs—avoid it in modern code.
2. **What is the difference between `==` and `===`?**
   *Answer:* `==` performs type coercion (`5 == "5"` is `true`). `===` checks both **value and type** (`5 === "5"` is `false`). Always prefer `===`.
3. **What is the difference between `null` and `undefined`?**
   *Answer:* `undefined` means a variable has been declared but not assigned a value yet. `null` is an intentional empty value set by the programmer.
4. **Explain `map`, `filter`, and `reduce`.**
   *Answer:* `map` transforms every element into a new array of the same length. `filter` returns a new array keeping only matching items. `reduce` combines all items into a single value (like a sum).
5. **What does the spread operator (`...`) do?**
   *Answer:* It expands elements of an array or properties of an object into a new array/object, allowing clean immutable copies and merges.
6. **What is event bubbling?**
   *Answer:* When an event fires on an inner element (like a `<button>`), it propagates upward through its parent elements (`<div>`, `<body>`, `document`).
7. **Why do we call `event.preventDefault()` on form submit?**
   *Answer:* By default, submitting an HTML `<form>` reloads the whole page. `preventDefault()` stops that reload so JavaScript (or React) can handle the data smoothly.
8. **What is a Promise and what are its 3 states?**
   *Answer:* A Promise represents a value that will finish in the future. Its states are **pending**, **fulfilled** (resolved), and **rejected**.
9. **Does `fetch()` reject when a server returns HTTP 404 or 500?**
   *Answer:* No—`fetch` only rejects on network failures. Always check `if (!response.ok)` and throw an error manually.
10. **Why is `try`/`catch`/`finally` useful?**
    *Answer:* It catches runtime errors gracefully so the app can display a friendly message instead of crashing, while `finally` always runs cleanup (like stopping a loading spinner).

---

**Ready to build real apps the modern way?** Continue to [04-react.md — React Notes →](./04-react.md)
