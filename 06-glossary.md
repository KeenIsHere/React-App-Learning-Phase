# 06 — Front-End Glossary (A to Z)

Every key word from Setup, HTML, CSS, JavaScript, React, Vite, and npm—explained in plain English with a tiny example and a link to where you learn it.

**Navigation:** [← 05-troubleshooting.md](./05-troubleshooting.md) | [Course Home](./README.md) | [Next: 07-exercises.md →](./07-exercises.md)

**Jump to letter:** [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [J](#j) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v)

---

## A

- **Accessibility (a11y)** — Designing websites so everyone can use them, including people using screen readers or keyboards only. *Example:* adding `alt` text to images and `<label>` to inputs. ([01-html.md](./01-html.md#410-accessibility-basics))
- **API (Application Programming Interface)** — A server address your app calls to send or receive data (usually JSON). *Example:* fetching todo items from a URL. ([03-javascript.md](./03-javascript.md#415-fetch--json-apis))
- **Array** — An ordered list of values inside `[ ]`, indexed starting at `0`. *Example:* `["Book", "Pen"]`. ([03-javascript.md](./03-javascript.md#48-arrays))
- **Arrow Function** — Short JavaScript function syntax using `=>`. *Example:* `const add = (a, b) => a + b;`. ([03-javascript.md](./03-javascript.md#410-modern-js-syntax-template-literals-arrow-functions-destructuring-spread))
- **`async` / `await`** — Keywords that let you write asynchronous Promise code cleanly line by line. *Example:* `const res = await fetch(url);`. ([03-javascript.md](./03-javascript.md#414-promises--asyncawait))
- **Attribute** — Extra information placed inside an HTML opening tag as `name="value"`. *Example:* `href="https://example.com"`. ([01-html.md](./01-html.md#42-tags-elements-nesting-and-attributes))

## B

- **Boolean** — A data type with only two possible values: `true` or `false`. ([03-javascript.md](./03-javascript.md#42-data-types))
- **Box Model** — Every HTML element's four rectangular layers: content, padding, border, and margin. ([02-css.md](./02-css.md#45-the-box-model))
- **Browser** — Software (Chrome, Edge, Firefox) that downloads and displays websites. ([00-setup.md](./00-setup.md#step-1-install-a-modern-web-browser))

## C

- **Callback Function** — A function passed into another function to be run later (like on a click or inside `.map()`). ([03-javascript.md](./03-javascript.md#413-events))
- **Cascade** — The CSS rule system that decides which style wins when rules conflict (specificity + source order). ([02-css.md](./02-css.md#42-cascade-inheritance-and-specificity))
- **Class Selector (`.name`)** — A reusable CSS selector matching any HTML element with `class="name"`. ([02-css.md](./02-css.md#41-selectors))
- **Component** — A reusable JavaScript function in React (starting with a Capital letter) that returns JSX UI. ([04-react.md](./04-react.md#42-components--component-tree))
- **Controlled Input** — A React form input whose `value` comes from state and updates via `onChange`. ([04-react.md](./04-react.md#48-controlled-forms))
- **CORS (Cross-Origin Resource Sharing)** — A browser security rule controlling which websites are allowed to fetch data from another domain. ([05-troubleshooting.md](./05-troubleshooting.md#cors-error-when-calling-an-api))
- **CSS (Cascading Style Sheets)** — The styling language that controls colors, fonts, spacing, and layout. ([02-css.md](./02-css.md))
- **CSS Grid** — A two-dimensional layout system for rows **and** columns together. ([02-css.md](./02-css.md#49-css-grid))
- **Custom Hook** — A reusable React helper function starting with `use` that calls built-in hooks. *Example:* `useLocalStorage`. ([04-react.md](./04-react.md#412-custom-hooks))

## D

- **Dependency Array** — The `[...]` second argument of `useEffect` telling React when to re-run the effect. ([04-react.md](./04-react.md#49-side-effects--useeffect))
- **Destructuring** — Unpacking values from arrays or objects directly into variables. *Example:* `const { name } = user;`. ([03-javascript.md](./03-javascript.md#410-modern-js-syntax-template-literals-arrow-functions-destructuring-spread))
- **DevTools** — Built-in browser panel (`F12` / `Cmd+Option+I`) for inspecting HTML, CSS, network requests, and Console errors. ([00-setup.md](./00-setup.md#verify-devtools-works))
- **DOM (Document Object Model)** — The live tree of objects a browser builds from HTML so JavaScript can read and change the page. ([03-javascript.md](./03-javascript.md#412-the-dom-document-object-model))

## E

- **Element** — An HTML opening tag + content + closing tag together. *Example:* `<p>Hello</p>`. ([01-html.md](./01-html.md#42-tags-elements-nesting-and-attributes))
- **Event** — An action happening on the page, such as `click`, `input`, or `submit`. ([03-javascript.md](./03-javascript.md#413-events))
- **Event Bubbling** — When an event triggered on a child element travels upward through its parent elements. ([03-javascript.md](./03-javascript.md#413-events))

## F

- **`fetch()`** — Built-in JavaScript function used to send HTTP requests to APIs and get responses back. ([03-javascript.md](./03-javascript.md#415-fetch--json-apis))
- **`filter()`** — Array method returning a new array containing only items that pass a test. ([03-javascript.md](./03-javascript.md#411-array-methods-map-filter-reduce))
- **Flexbox** — A one-dimensional CSS layout system for arranging items in a single row **or** column. ([02-css.md](./02-css.md#48-flexbox))
- **Fragment (`<>...</>`)** — An invisible React wrapper letting you return multiple sibling elements without adding an extra `<div>`. ([04-react.md](./04-react.md#41-jsx))
- **Function** — A reusable block of code that takes inputs (parameters) and can return an output. ([03-javascript.md](./03-javascript.md#46-functions))

## G

- **Git** — A version control tool that records snapshots of your code history so you can undo mistakes and collaborate. ([00-setup.md](./00-setup.md#step-5-install-git))

## H

- **HMR (Hot Module Replacement)** — A Vite feature that updates your running app in the browser almost instantly when you save a file. ([04-react.md](./04-react.md#2-setup-create-a-react-app-with-vite-never-cra))
- **Hook** — A special React function starting with `use` (like `useState`, `useEffect`) that adds state or lifecycle powers to components. ([04-react.md](./04-react.md#44-state--usestate))
- **HTML (HyperText Markup Language)** — The markup language that structures webpage content. ([01-html.md](./01-html.md))
- **HTTP** — The protocol browsers and servers use to request and send web pages and API data. ([README.md](./README.md#how-the-web-works-in-5-minutes))

## I

- **ID Selector (`#name`)** — A unique CSS selector matching one element with `id="name"`. ([02-css.md](./02-css.md#41-selectors))
- **Immutability** — Updating arrays/objects by creating **new copies** (`[...arr, item]`) instead of editing the original in place. Required for React state! ([04-react.md](./04-react.md#44-state--usestate))

## J

- **JSON (JavaScript Object Notation)** — Lightweight text format used by APIs to send data back and forth. *Example:* `{"name":"Alex"}`. ([03-javascript.md](./03-javascript.md#415-fetch--json-apis))
- **JSX** — HTML-like syntax written inside JavaScript files that React turns into UI elements. ([04-react.md](./04-react.md#41-jsx))

## K

- **Key (`key` prop)** — A unique, stable identifier required on each item returned from `.map()` in React lists. ([04-react.md](./04-react.md#47-lists-and-keys))

## L

- **`localStorage`** — Browser storage that saves small key-value strings even after refreshing the page. ([03-javascript.md](./03-javascript.md#5-mini-project-interactive-todo-list-app))
- **Loop** — Code that repeats actions until a condition ends (`for`, `while`, `for...of`). ([03-javascript.md](./03-javascript.md#45-loops-for-while-forof))
- **LTS (Long-Term Support)** — The most stable, recommended version of Node.js for real projects and learning. ([00-setup.md](./00-setup.md#step-4-install-nodejs-lts))

## M

- **`map()`** — Array method that transforms every item into a new array of the same length. ([03-javascript.md](./03-javascript.md#411-array-methods-map-filter-reduce))
- **Media Query** — A CSS rule (`@media (min-width: 768px)`) that only applies on matching screen widths. ([02-css.md](./02-css.md#410-responsive-design--media-queries))
- **Module** — A separate JS file that shares code using `export` and loads code using `import`. ([03-javascript.md](./03-javascript.md#416-modules-import--export))

## N

- **Node.js** — Software that runs JavaScript outside the browser and powers tools like npm and Vite. ([00-setup.md](./00-setup.md#step-4-install-nodejs-lts))
- **`node_modules/`** — Folder holding downloaded npm packages. Never edit it manually or push it to Git. ([04-react.md](./04-react.md#understanding-vite-project-folders))
- **npm (Node Package Manager)** — Tool installed with Node.js for downloading and managing JavaScript libraries. ([00-setup.md](./00-setup.md#step-4-install-nodejs-lts))
- **`null`** — An intentional empty value set by the programmer. ([03-javascript.md](./03-javascript.md#42-data-types))

## O

- **Object** — A collection of `key: value` pairs inside `{ }`. *Example:* `{ name: "Alex", age: 22 }`. ([03-javascript.md](./03-javascript.md#49-objects))

## P

- **`package.json`** — The project manifest file listing dependencies, versions, and scripts (`dev`, `build`). ([04-react.md](./04-react.md#understanding-vite-project-folders))
- **Promise** — A JavaScript object representing an operation that finishes in the future (*pending*, *fulfilled*, or *rejected*). ([03-javascript.md](./03-javascript.md#414-promises--asyncawait))
- **Prop Drilling** — Passing props down through many middle components that do not need them. ([04-react.md](./04-react.md#411-usecontext))
- **Props** — Read-only data passed from a parent React component to a child component. ([04-react.md](./04-react.md#43-props-one-way-data-flow))

## Q

- **Query Selector (`querySelector`)** — DOM method that finds the first HTML element matching a CSS selector. ([03-javascript.md](./03-javascript.md#412-the-dom-document-object-model))

## R

- **React** — A JavaScript library for building interactive UIs out of reusable components. ([04-react.md](./04-react.md))
- **React Router** — Library for navigating between pages/URLs in a React SPA without full reloads. ([04-react.md](./04-react.md#414-react-router-v8))
- **`reduce()`** — Array method that combines every item into one single value (like a cart total). ([03-javascript.md](./03-javascript.md#411-array-methods-map-filter-reduce))
- **Re-render** — When React calls your component function again to update the screen after state or props change. ([04-react.md](./04-react.md#44-state--usestate))
- **Responsive Design** — Building layouts that adapt cleanly across phones, tablets, and desktop screens. ([02-css.md](./02-css.md#410-responsive-design--media-queries))

## S

- **Scope** — The region of code where a variable can be accessed (global, function, or block scope). ([03-javascript.md](./03-javascript.md#47-scope))
- **Selector** — CSS pattern targeting HTML elements (`p`, `.card`, `#id`). ([02-css.md](./02-css.md#41-selectors))
- **Semantic HTML** — HTML tags chosen for their meaning (`<header>`, `<nav>`, `<main>`, `<footer>`). ([01-html.md](./01-html.md#49-semantic-elements))
- **Side Effect** — Work outside rendering JSX, such as fetching an API, timers, or editing `document.title`. ([04-react.md](./04-react.md#49-side-effects--useeffect))
- **SPA (Single-Page Application)** — A web app that loads one HTML file and swaps views dynamically using JavaScript. ([04-react.md](./04-react.md#1-introduction-why-react))
- **Specificity** — Score CSS uses to decide which conflicting selector wins (`inline > #id > .class > element`). ([02-css.md](./02-css.md#42-cascade-inheritance-and-specificity))
- **Spread Operator (`...`)** — Expands an array or object to copy or merge values cleanly without mutating the original. ([03-javascript.md](./03-javascript.md#410-modern-js-syntax-template-literals-arrow-functions-destructuring-spread))
- **State** — Component memory managed by `useState`; changing it re-renders the UI. ([04-react.md](./04-react.md#44-state--usestate))
- **String** — Text data wrapped in quotes (`"hello"`, `'hi'`, or backticks `` `hi` ``). ([03-javascript.md](./03-javascript.md#42-data-types))

## T

- **Tag** — Angle-bracket keyword marking the start (`<p>`) or end (`</p>`) of HTML content. ([01-html.md](./01-html.md#42-tags-elements-nesting-and-attributes))
- **Template Literal** — Backtick string (`` ` ``) allowing embedded variables via `${value}`. ([03-javascript.md](./03-javascript.md#410-modern-js-syntax-template-literals-arrow-functions-destructuring-spread))
- **Ternary Operator (`? :`)** — Short one-line `condition ? ifTrue : ifFalse` expression. ([03-javascript.md](./03-javascript.md#44-conditions-ifelse-ternary-switch))
- **Transition** — CSS rule that animates property changes smoothly over time. ([02-css.md](./02-css.md#411-transitions))

## U

- **`undefined`** — Default value of a variable declared without an initial value (or a missing object property). ([03-javascript.md](./03-javascript.md#42-data-types))
- **`useContext`** — React hook that reads shared data from a Context Provider without prop drilling. ([04-react.md](./04-react.md#411-usecontext))
- **`useEffect`** — React hook for running side effects (API calls, timers, `localStorage`) after render. ([04-react.md](./04-react.md#49-side-effects--useeffect))
- **`useRef`** — React hook storing a mutable value or DOM element reference without causing re-renders. ([04-react.md](./04-react.md#410-useref))
- **`useState`** — React hook that adds reactive state memory to a component. ([04-react.md](./04-react.md#44-state--usestate))

## V

- **Variable** — A named container storing a value (`const` or `let`). ([03-javascript.md](./03-javascript.md#41-variables-const-let-why-not-var))
- **Vite** — Fast modern build tool and dev server used to create and bundle React projects. ([04-react.md](./04-react.md#2-setup-create-a-react-app-with-vite-never-cra))
- **Void Tag** — Self-closing HTML tag with no content inside (`<img />`, `<br />`, `<hr />`). ([01-html.md](./01-html.md#42-tags-elements-nesting-and-attributes))

---

**Ready to test your skills?** Go to [07-exercises.md — Practice Tasks & Mini Projects →](./07-exercises.md)
