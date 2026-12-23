# Front-End Development Course Notes (Zero to React)

Welcome! These notes are written for fresher interns who have **never programmed before**. We start from installing your tools, move step by step through **HTML**, **CSS**, and **JavaScript**, and finish by building modern web applications with **React**, **Vite**, and **React Router**.

Every lesson uses plain English, real-world analogies, visual diagrams, runnable code examples, and clickable **Preview** buttons (`<details>`) that explain code line by line and word by word.

> [!TIP]
> Whenever you see a button like **🔍 Preview: Line-by-line explanation**, click it in VS Code Markdown Preview, GitHub, or any Markdown viewer to expand the breakdown. Try reading the code yourself first, then click the button to check your understanding!

---

## Table of Contents

- [Who This Course Is For](#who-this-course-is-for)
- [How the Web Works in 5 Minutes](#how-the-web-works-in-5-minutes)
- [Course Files & Learning Order](#course-files--learning-order)
- [8-Week Intern Study Plan](#8-week-intern-study-plan)
- [How to Study With These Notes](#how-to-study-with-these-notes)
- [Software Versions Used in These Notes](#software-versions-used-in-these-notes)
- [Quick Links](#quick-links)

---

## Who This Course Is For

- Complete beginners with **zero coding experience**.
- Interns joining a front-end team who want a clear, calm, step-by-step path.
- Anyone who wants to understand **why** code works, not just copy-paste it.

You do **not** need to be great at math. You only need curiosity, patience, and willingness to type every example yourself.

---

## How the Web Works in 5 Minutes

When you open a website in a **browser** (like Chrome, Edge, or Firefox), your computer sends a request over the internet to another computer called a **server** (a computer that stores website files). The server sends back files that your browser turns into the page you see.

```mermaid
sequenceDiagram
    participant You as You (User)
    participant Browser as Web Browser (Chrome)
    participant Server as Web Server (Host)
    You->>Browser: Type a website address (URL)
    Browser->>Server: Request page files (HTTP)
    Server-->>Browser: Send HTML, CSS, JavaScript files
    Browser-->>You: Draw the interactive webpage on screen
```

Think of building a webpage like building a house or a person:

| Technology | Role | Real-World Analogy | File Extension |
| --- | --- | --- | --- |
| **HTML** | Structure and content | Skeleton of a house (walls, doors, rooms) | `.html` |
| **CSS** | Colors, layout, and style | Paint, furniture, and interior design | `.css` |
| **JavaScript** | Logic and interactivity | Electricity, plumbing, and light switches | `.js` |
| **React** | Organized, reusable UI | Prefabricated smart rooms you can reuse anywhere | `.jsx` |

```mermaid
flowchart LR
    HTML["1. HTML (Structure)"] --> CSS["2. CSS (Style & Layout)"]
    CSS --> JS["3. JavaScript (Interactivity)"]
    JS --> React["4. React (Reusable UI Apps)"]
```

You should learn them in this exact order. Trying to learn React before HTML, CSS, and JavaScript is like trying to build a skyscraper before learning how to lay a brick.

---

## Course Files & Learning Order

Follow the files from top to bottom. Use `05-troubleshooting.md` and `06-glossary.md` whenever you get stuck or forget a word.

| Order | File | What You Will Learn | Estimated Time |
| --- | --- | --- | --- |
| 0 | [00-setup.md](./00-setup.md) | Install VS Code, Node.js (LTS), Git, browser, and extensions on Windows, macOS, and Linux | 2–3 hours |
| 1 | [01-html.md](./01-html.md) | Document structure, tags, text, links, images, lists, tables, forms, semantic HTML, accessibility | 4–5 days |
| 2 | [02-css.md](./02-css.md) | Selectors, cascade, box model, units, colors, typography, display, position, Flexbox, Grid, responsive design, transitions | 1.5 weeks |
| 3 | [03-javascript.md](./03-javascript.md) | Variables, data types, logic, loops, functions, arrays, objects, modern syntax, DOM, events, promises, `async`/`await`, `fetch`, modules, error handling | 2–2.5 weeks |
| 4 | [04-react.md](./04-react.md) | Vite setup, JSX, components, props, state, events, lists, forms, hooks (`useState`, `useEffect`, `useRef`, `useContext`, custom hooks), API calls, React Router, build & deploy | 2.5–3 weeks |
| Ref | [05-troubleshooting.md](./05-troubleshooting.md) | Common errors, exact messages, causes, step-by-step fixes, and how to prevent them | Use anytime |
| Ref | [06-glossary.md](./06-glossary.md) | Every key front-end term explained simply from A to Z | Use anytime |
| Lab | [07-exercises.md](./07-exercises.md) | Practice tasks and mini projects with hints and collapsible solutions | Alongside each module |
| Guide | [teacherguide.md](./teacherguide.md) | Day 1 lesson plan, analogies, layout & framework guide, career paths, and top 12 student confusions | For instructors |

---

## 8-Week Intern Study Plan

Assuming **2–3 hours per day, 5 days a week** (about 10–15 hours per week):

| Week | Focus | What to Read & Build | Milestone Check |
| --- | --- | --- | --- |
| **Week 1** | Setup & HTML | Read [00-setup.md](./00-setup.md) and [01-html.md](./01-html.md). Build the Accessible Profile & Contact Page mini project. | You can create a valid, accessible HTML page and open it with Live Server. |
| **Week 2** | CSS Foundations | Read [02-css.md](./02-css.md) (selectors, cascade, colors, typography, units, box model, display, position). | You can style text, boxes, spacing, and position badges/headers accurately. |
| **Week 3** | CSS Layouts | Finish [02-css.md](./02-css.md) (Flexbox, Grid, responsive design, transitions). Build the Responsive Profile Card & Team Showcase. | Your page looks clean on both phone and desktop widths. |
| **Week 4** | JavaScript Basics | Read [03-javascript.md](./03-javascript.md) (variables through objects, scope, modern syntax, `map`/`filter`/`reduce`). | You can run JS with Node.js and transform lists of data comfortably. |
| **Week 5** | JavaScript in the Browser | Finish [03-javascript.md](./03-javascript.md) (DOM, events, promises, `async`/`await`, `fetch`, modules, error handling). Build the Todo List app. | Your Todo app adds, completes, deletes, filters, and saves tasks. |
| **Week 6** | React Fundamentals | Read [04-react.md](./04-react.md) (Vite setup, JSX, components, props, state, events, conditional rendering, lists/keys, forms). | You can build interactive components with `useState` inside a Vite app. |
| **Week 7** | React Hooks & APIs | Finish [04-react.md](./04-react.md) (`useEffect`, `useRef`, `useContext`, custom hooks, API calls, React Router). | You can fetch API data with loading/error states and navigate between pages. |
| **Week 8** | Mini Project & Review | Build the Multi-Page Task Tracker mini project in [04-react.md](./04-react.md), do the capstone in [07-exercises.md](./07-exercises.md), review interview Q&As. | You can build, run `npm run build`, and explain your app clearly. |

```mermaid
flowchart TD
    W1["Week 1: Setup + HTML"] --> W2["Week 2: CSS Basics"]
    W2 --> W3["Week 3: CSS Layout + Responsive"]
    W3 --> W4["Week 4: JS Core Logic"]
    W4 --> W5["Week 5: JS DOM + Events + Fetch"]
    W5 --> W6["Week 6: React Core"]
    W6 --> W7["Week 7: Hooks + API + Router"]
    W7 --> W8["Week 8: Build + Deploy + Review"]
```

---

## How to Study With These Notes

Use this 5-step loop for every single concept:

1. **Read** the simple explanation and real-world analogy.
2. **Type** the code example yourself (do not copy-paste on your first try).
3. **Run** it and compare with the expected output.
4. **Click the Preview button** (`🔍 Preview: Line-by-line explanation`) to understand every single word and symbol.
5. **Break it on purpose** — change one word or remove a semicolon, see what error appears, then fix it.

<details>
<summary>🔍 Preview: Example of how our line-by-line Preview buttons work</summary>

Here is a tiny sample code line:

```html
<p>Hello, Intern!</p>
```

| Part | Word / Symbol | What It Means |
| --- | --- | --- |
| `<p>` | Opening paragraph tag | Tells the browser: "Start a paragraph of text here." |
| `Hello, Intern!` | Content | The exact text the user sees on screen. |
| `</p>` | Closing paragraph tag | Tells the browser: "This paragraph ends here." |

Every topic file (`01-html.md` through `04-react.md`) includes buttons like this so you never feel lost.

</details>

---

## Software Versions Used in These Notes

Checked against official documentation on **December 23, 2026**:

| Tool / Library | Current Stable Version | Official Source |
| --- | --- | --- |
| **Node.js (Active LTS)** | `26` (*Lithium*) — Vite requires `20.19+` or `22.12+` | [nodejs.org](https://nodejs.org) |
| **Vite** | `8.4.5` (`create-vite` `9.4.2`) | [vite.dev](https://vite.dev) |
| **React** | `19` (`19.3.x`) | [react.dev](https://react.dev) |
| **React Router** | `v8` (`8.5.5`) | [reactrouter.com](https://reactrouter.com) |

> [!NOTE]
> Code examples in `03-javascript.md` were tested locally with Node.js `v24.2.0` and npm `11.3.0`. Browser-only UI examples (HTML/CSS rendering, DOM events, React pages) are noted clearly where they were not executed in a headless browser.

---

## Quick Links

- **Next step:** [00-setup.md — Install Your Tools](./00-setup.md)
- **Stuck on an error?** [05-troubleshooting.md — Troubleshooting Guide](./05-troubleshooting.md)
- **Forgot what a word means?** [06-glossary.md — A–Z Glossary](./06-glossary.md)
- **Want more practice?** [07-exercises.md — Exercises & Mini Projects](./07-exercises.md)
