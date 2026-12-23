# 01 — HTML (HyperText Markup Language)

HTML is the **first building block** of every website on earth. It tells the browser **what** content is on the page—headings, paragraphs, links, images, lists, tables, and forms.

**Navigation:** [← 00-setup.md](./00-setup.md) | [Course Home](./README.md) | [Next: 02-css.md →](./02-css.md)

> [!NOTE]
> **Testing note:** HTML examples in this file are standard, browser-ready code. They were **not** executed in a headless browser in this environment—open them with **Live Server** in Chrome/Edge/Firefox to see the visual output.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Setup: Your First HTML Page](#2-setup-your-first-html-page)
3. [Learning Objectives](#3-learning-objectives)
4. [Core Concepts (Easiest to Hardest)](#4-core-concepts-easiest-to-hardest)
   - [4.1 Document Structure](#41-document-structure)
   - [4.2 Tags, Elements, Nesting, and Attributes](#42-tags-elements-nesting-and-attributes)
   - [4.3 Text Elements](#43-text-elements)
   - [4.4 Links (`<a>`)](#44-links-a)
   - [4.5 Images (`<img>`)](#45-images-img)
   - [4.6 Lists (`<ul>`, `<ol>`, `<li>`)](#46-lists-ul-ol-li)
   - [4.7 Tables (`<table>`)](#47-tables-table)
   - [4.8 Forms (`<form>`, `<label>`, `<input>`, `<button>`)](#48-forms-form-label-input-button)
   - [4.9 Semantic Elements](#49-semantic-elements)
   - [4.10 Accessibility Basics](#410-accessibility-basics)
5. [Mini Project: Accessible Profile & Contact Page](#5-mini-project-accessible-profile--contact-page)
6. [Troubleshooting for HTML](#6-troubleshooting-for-html)
7. [Key Words, Cheat Sheet & 10 Interview Questions](#7-key-words-cheat-sheet--10-interview-questions)

---

## 1. Introduction

- **What it is:** **HTML** stands for *HyperText Markup Language*. A **markup language** wraps plain text in labels (called **tags**) so the browser knows what each piece *means* (a heading, a button, a link, an image).
- **Why it exists:** Without HTML, a webpage would just be one giant unformatted wall of text. HTML gives content structure and meaning so browsers, search engines (like Google), and screen readers (tools for blind users) can read it properly.
- **Where it is used:** **Every single website and web app**—Google Search, YouTube, Amazon, banking portals, and even React apps (React ultimately generates HTML for the browser).

> [!IMPORTANT]
> HTML is **not** a programming language (it cannot do math or `if/else` decisions). It is a **markup language** that describes content structure.

---

## 2. Setup: Your First HTML Page

1. Open your `web-learning` folder in VS Code (created in [00-setup.md](./00-setup.md)).
2. Create a new folder named `01-html-practice`.
3. Inside `01-html-practice`, create a new file named **`index.html`**. *(Web servers look for `index.html` first as the home page.)*
4. Type this code and save (`Ctrl+S` on Windows/Linux, `Cmd+S` on macOS):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Webpage</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>I am learning HTML.</p>
  </body>
</html>
```

5. **Run it:** Right-click `index.html` in VS Code → click **Open with Live Server**.
6. **Check that it works:** Your browser opens showing a big bold heading **Hello, World!** and the sentence **I am learning HTML.** below it. The browser tab says **My First Webpage**.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Code | Meaning |
| --- | --- | --- |
| 1 | `<!DOCTYPE html>` | Tells the browser to use modern **HTML5** rules. |
| 2 | `<html lang="en">` | Root container wrapping the whole page. `lang="en"` says the page is in English (helps screen readers pronounce words correctly). |
| 3 | `<head>` | Starts the **settings/info** section (NOT visible inside the white page area). |
| 4 | `<meta charset="UTF-8" />` | Supports all letters, symbols, and emojis properly (UTF-8 encoding). |
| 5 | `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` | Makes the page match the screen width on phones and laptops. |
| 6 | `<title>My First Webpage</title>` | Sets the text shown on the **browser tab** and Google search results. |
| 7 | `</head>` | Ends the info section. |
| 8 | `<body>` | Starts the **visible** part of the page. Everything users see goes here. |
| 9 | `<h1>Hello, World!</h1>` | A top-level main heading (`h1` = heading level 1). |
| 10 | `<p>I am learning HTML.</p>` | A paragraph of text. |
| 11–12 | `</body>` `</html>` | Closes the body and the entire HTML document. |

</details>

---

## 3. Learning Objectives

By the end of this file, you will be able to:
- Build a valid HTML5 document from scratch.
- Write clean, properly nested tags and attributes.
- Display headings, paragraphs, links, images, lists, and tables.
- Create usable forms with labels, inputs, dropdowns, and buttons.
- Organize pages with semantic HTML tags and basic accessibility rules.

---

## 4. Core Concepts (Easiest to Hardest)

### 4.1 Document Structure

- **Simple explanation:** Every HTML page has two main sections inside `<html>`: `<head>` (invisible setup info) and `<body>` (visible page content).
- **Real-world analogy:** Think of a **book**. The `<head>` is the cover info, ISBN, and copyright page. The `<body>` is the chapters readers actually read.
- **Diagram (DOM Tree — Document Object Model):** A browser reads your HTML and builds a family tree of elements.

```mermaid
flowchart TD
    Doc["html (Root)"] --> Head["head (Metadata / Invisible)"]
    Doc --> Body["body (Visible Content)"]
    Head --> Meta["meta (charset, viewport)"]
    Head --> Title["title (Browser tab name)"]
    Body --> H1["h1 (Main heading)"]
    Body --> P["p (Paragraph)"]
```

- **Code example:** *(See the working `index.html` in [Section 2](#2-setup-your-first-html-page).)*
  - **Expected output:** Browser tab reads `My First Webpage`; page shows large **Hello, World!** followed by `I am learning HTML.`
- **Real-world use:** Every login page, shopping cart, todo list, and profile card sits inside this exact `<!DOCTYPE html> ... <body>` skeleton.
- **Common mistakes & fixes:**
  - *Mistake:* Putting visible text inside `<head>`. → *Fix:* Only put `<meta>`, `<title>`, `<link>`, etc. inside `<head>`. Put visible content inside `<body>`.
  - *Mistake:* Forgetting `<!DOCTYPE html>`. → *Fix:* Always make it line 1 so the browser does not enter "quirks mode" (old broken layout rules).

---

### 4.2 Tags, Elements, Nesting, and Attributes

- **Simple explanation:**
  - A **tag** is a keyword inside angle brackets (`<p>` or `</p>`).
  - An **element** is the opening tag + content + closing tag together (`<p>Hi</p>`).
  - **Nesting** means putting one element *inside* another cleanly (like Russian dolls).
  - An **attribute** gives extra information inside the **opening tag** using `name="value"`.
  - Some tags are **void (self-closing)**—they have no content inside, like `<img />`, `<br />`, `<hr />`.
- **Real-world analogy:** Think of a **shipping box**. `<p>` is opening the box, `Hello` is the item inside, `</p>` is taping it shut. An **attribute** like `id="greeting"` is the sticker on the outside describing the box.
- **Diagram:**

```mermaid
flowchart LR
    Open["Opening Tag: &lt;a href='https://example.com'&gt;"] --> Content["Content: Visit Site"] --> Close["Closing Tag: &lt;/a&gt;"]
```

- **Runnable code example:**

```html
<p id="welcome" title="Greeting message">
  Welcome to <strong>our team</strong>!
</p>
```

- **Expected output:** Shows **Welcome to our team!** where **our team** is bold. Hovering your mouse over the text shows a tooltip: `Greeting message`.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | What It Means |
| --- | --- |
| `<p` | Starts a paragraph opening tag. |
| `id="welcome"` | Attribute naming this element uniquely (`welcome`). Always put attribute values in quotes `" "`. |
| `title="Greeting message"` | Built-in attribute that shows a small tooltip when hovering with a mouse. |
| `>` | Finishes the opening tag. |
| `Welcome to ` | Plain text inside the paragraph. |
| `<strong>our team</strong>` | A **nested** element that marks `our team` as strongly important (browsers make it bold). |
| `!` | Plain text after the `<strong>` element. |
| `</p>` | Closes the paragraph tag. |

</details>

- **Real-world use:** On a **profile card**, `id="profile-1"` identifies the card and `<strong>` highlights the user's name or job title.
- **Common mistakes & fixes:**
  - *Mistake:* Crossing tags: `<p><strong>Hi</p></strong>`. → *Fix:* Always close the **inner** tag first: `<p><strong>Hi</strong></p>`.
  - *Mistake:* Forgetting quotes or closing `>` on an attribute. → *Fix:* Always write `name="value"` and close the opening bracket `>`.

---

### 4.3 Text Elements

- **Simple explanation:** HTML gives 6 heading levels (`<h1>` largest/most important down to `<h6>` smallest), paragraphs (`<p>`), bold (`<strong>`), italic (`<em>` for emphasis), line break (`<br />`), and horizontal line (`<hr />`).
- **Real-world analogy:** Headings are like a **newspaper**: `<h1>` is the front-page headline, `<h2>` is the section title, `<h3>` is a sub-heading, and `<p>` is the article text.
- **Diagram (Heading Hierarchy):**

```mermaid
flowchart TD
    H1["h1: Page Title (Use 1 per page)"] --> H2A["h2: About Me"]
    H1 --> H2B["h2: My Projects"]
    H2B --> H3["h3: Todo List App"]
    H2B --> P["p: Regular body text"]
```

- **Runnable code example:**

```html
<h1>Alex Rivera</h1>
<h2>Front-End Intern</h2>
<p>I enjoy building <strong>clean</strong> and <em>accessible</em> websites.</p>
<hr />
<p>Line one.<br />Line two.</p>
```

- **Expected output:** Big heading **Alex Rivera**, smaller heading **Front-End Intern**, a sentence with bold **clean** and italic *accessible*, a thin dividing line, then two lines stacked tightly together.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `<h1>Alex Rivera</h1>` | Main title of the page. Stick to **one `<h1>` per page** for SEO and accessibility. |
| `<h2>Front-End Intern</h2>` | Section heading directly under `<h1>`. |
| `<p>...<strong>clean</strong>...<em>accessible</em>...</p>` | Paragraph containing `<strong>` (important/bold) and `<em>` (emphasized/italic). |
| `<hr />` | *Horizontal Rule* — draws a thematic divider line. |
| `<br />` | *Break* — forces a new line inside the same paragraph (good for addresses/poems, not page spacing). |

</details>

- **Real-world use:** Used in every **profile card**, blog post, product description, and login page title.
- **Common mistakes & fixes:**
  - *Mistake:* Picking `<h4>` just because `<h1>` looks too big. → *Fix:* Pick headings by **meaning/order**, and change font size later with CSS.
  - *Mistake:* Using `<br /><br /><br />` to add vertical space. → *Fix:* Use CSS `margin` or `padding` instead.

---

### 4.4 Links (`<a>`)

- **Simple explanation:** The `<a>` tag (*anchor*) creates a clickable **hyperlink**. The `href` attribute (*hypertext reference*) holds the destination address.
  - **Absolute URL:** Full web address starting with `https://` (external site).
  - **Relative URL:** Path to another file in your own project (like `about.html`).
- **Real-world analogy:** A link is a **portal door**. The text between `<a>` and `</a>` is the sign on the door; `href` is where the door leads.
- **Diagram:**

```mermaid
flowchart LR
    Click["User clicks &lt;a href='...'&gt;"] --> Check{"Starts with https://?"}
    Check -->|Yes| Ext["External site (Absolute URL)"]
    Check -->|No| Int["Local file (Relative URL)"]
```

- **Runnable code example:**

```html
<p>
  Learn more on
  <a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
    MDN Web Docs
  </a>.
</p>
<p><a href="./about.html">Read my About page</a></p>
<p><a href="#contact">Jump to Contact section</a></p>
```

- **Expected output:** Three blue underlined clickable links. The first opens MDN in a new browser tab; the second looks for `about.html` in the same folder; the third scrolls down to an element with `id="contact"`.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Word / Attribute | What It Means |
| --- | --- |
| `<a ...>` | Anchor tag that makes text clickable. |
| `href="..."` | Destination address (URL, local file path, or `#id` anchor). |
| `target="_blank"` | Opens the link in a **new tab**. |
| `rel="noopener noreferrer"` | Security best practice with `target="_blank"` so the new tab cannot control your original tab. |
| `MDN Web Docs` | The visible clickable label. |
| `./about.html` | `./` means "in the **current** folder", then open `about.html`. |
| `#contact` | `#` jumps to an element on the **same page** that has `id="contact"`. |

</details>

- **Real-world use:** Navigation bars, "Forgot password?" links on a **login form**, "View product" links in a **shopping cart**.
- **Common mistakes & fixes:**
  - *Mistake:* Writing `href="google.com"` without `https://`. → *Fix:* Browser thinks it is a local file! Always include `https://` for external websites.
  - *Mistake:* Writing vague text like "Click here". → *Fix:* Describe where the link goes ("Download PDF resume") for accessibility and SEO.

---

### 4.5 Images (`<img>`)

- **Simple explanation:** The `<img>` tag embeds an image. It is a **void tag** (no closing tag). It **always** needs two attributes:
  - `src` (*source*): path or URL to the image file.
  - `alt` (*alternative text*): short description shown if the image fails to load and read aloud by screen readers.
- **Real-world analogy:** `<img>` is a **picture frame** on a wall. `src` is the photo inside; `alt` is the caption read to someone who cannot see the photo.
- **Diagram (Folder Path Example):**

```mermaid
flowchart TD
    Root["01-html-practice/"] --> Index["index.html"]
    Root --> Images["images/"]
    Images --> Avatar["avatar.png (src='./images/avatar.png')"]
```

- **Runnable code example:**

```html
<img
  src="https://via.placeholder.com/150"
  alt="Square placeholder avatar for Alex Rivera"
  width="150"
  height="150"
/>
```

*(Or with a local file saved inside an `images/` folder: `src="./images/avatar.png"`.)*

- **Expected output:** A 150×150 pixel square image. If you are offline, the browser displays a broken-image icon with the text `Square placeholder avatar for Alex Rivera`.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | What It Means |
| --- | --- |
| `<img` | Image void tag (does not wrap text and has no `</img>`). |
| `src="..."` | Where the image file lives (URL or local path). |
| `alt="..."` | Required text description for accessibility & broken images. |
| `width="150"` | Reserves 150px width so the page does not jump while loading. |
| `height="150"` | Reserves 150px height (matching aspect ratio avoids stretching). |
| `/>` | Ends the void tag. |

</details>

- **Real-world use:** Avatars on a **profile card**, product photos in a **shopping cart**, company logo in a navbar.
- **Common mistakes & fixes:**
  - *Mistake:* Using `C:\Users\Name\Desktop\photo.jpg` as `src`. → *Fix:* That only works on your laptop! Put images inside your project folder (like `./images/photo.jpg`) and use a **relative path**.
  - *Mistake:* Skipping `alt`. → *Fix:* Always include `alt`. If an image is purely decorative, use `alt=""` (empty quotes).

---

### 4.6 Lists (`<ul>`, `<ol>`, `<li>`)

- **Simple explanation:**
  - `<ul>` (*unordered list*) creates bullet points (order does not matter).
  - `<ol>` (*ordered list*) creates numbered steps (order matters).
  - `<li>` (*list item*) wraps each item inside either list.
- **Real-world analogy:** `<ul>` is a **grocery list** (milk, eggs, bread). `<ol>` is a **cooking recipe** (Step 1, Step 2, Step 3).
- **Diagram:**

```mermaid
flowchart TD
    UL["ul (Unordered List)"] --> LI1["li: HTML"]
    UL --> LI2["li: CSS"]
    OL["ol (Ordered List)"] --> LI3["li: Open VS Code"]
    OL --> LI4["li: Write code"]
```

- **Runnable code example:**

```html
<h3>Skills</h3>
<ul>
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
</ul>

<h3>Morning Setup</h3>
<ol>
  <li>Open VS Code</li>
  <li>Start Live Server</li>
</ol>
```

- **Expected output:** A bulleted list (`• HTML`, `• CSS`, `• JavaScript`) and a numbered list (`1. Open VS Code`, `2. Start Live Server`).

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Tag | Meaning |
| --- | --- |
| `<h3>Skills</h3>` | Sub-heading introducing the list. |
| `<ul> ... </ul>` | Unordered (bullet) list container. |
| `<ol> ... </ol>` | Ordered (numbered) list container. |
| `<li>...</li>` | One single list item. **Only `<li>` should be direct children of `<ul>`/`<ol>`.** |

</details>

- **Real-world use:** Navigation menus, items in a **todo list**, product features in a **shopping cart**.
- **Common mistakes & fixes:**
  - *Mistake:* Putting `<p>` or plain text directly inside `<ul>` without `<li>`. → *Fix:* Always wrap each item in `<li>...</li>`.

---

### 4.7 Tables (`<table>`)

- **Simple explanation:** Tables display **tabular data** (rows and columns, like a spreadsheet).
  - `<table>`: whole table
  - `<thead>`: header row group
  - `<tbody>`: data rows group
  - `<tr>`: *table row*
  - `<th>`: *table header* cell (bold & centered by default)
  - `<td>`: *table data* cell
- **Real-world analogy:** Exactly like a **Google Sheet** or **Excel spreadsheet**.
- **Diagram:**

```mermaid
flowchart TD
    T["table"] --> TH["thead (Column titles)"]
    T --> TB["tbody (Data rows)"]
    TH --> TR1["tr (Row)"]
    TR1 --> TH1["th: Day"]
    TR1 --> TH2["th: Topic"]
    TB --> TR2["tr (Row)"]
    TR2 --> TD1["td: Monday"]
    TR2 --> TD2["td: HTML"]
```

- **Runnable code example:**

```html
<table>
  <caption>Week 1 Study Plan</caption>
  <thead>
    <tr>
      <th scope="col">Day</th>
      <th scope="col">Topic</th>
      <th scope="col">Hours</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Monday</td>
      <td>HTML Basics</td>
      <td>2</td>
    </tr>
    <tr>
      <td>Tuesday</td>
      <td>Forms & Tables</td>
      <td>3</td>
    </tr>
  </tbody>
</table>
```

- **Expected output:** A clean 3-column grid with title **Week 1 Study Plan**, bold headers (`Day | Topic | Hours`), and two rows below. *(Default HTML tables have no borders until you style them with CSS.)*

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `<caption>` | Gives the table a title (great for screen readers). |
| `<thead>` / `<tbody>` | Separates header rows from data rows. |
| `<tr>` | One horizontal row. |
| `<th scope="col">` | Header cell. `scope="col"` tells screen readers this header labels the **column** below it. |
| `<td>` | Regular data cell. |

</details>

- **Real-world use:** Order summary inside a **shopping cart**, pricing comparison, intern schedules.
- **Common mistakes & fixes:**
  - *Mistake:* Using `<table>` to design your whole page layout. → *Fix:* Only use tables for **spreadsheet-like data**. Use CSS Flexbox/Grid for page layouts.

---

### 4.8 Forms (`<form>`, `<label>`, `<input>`, `<button>`)

- **Simple explanation:** Forms collect information typed or chosen by users (emails, passwords, messages, checkboxes).
  - `<label for="email">` describes what to type. Its `for` attribute **must match** the input's `id`.
  - `<input>` lets users enter data. Its `type` controls the keyboard/validation (`text`, `email`, `password`, `number`, `checkbox`, `radio`).
  - `<textarea>` is for multi-line text.
  - `<select>` + `<option>` create a dropdown menu.
  - `<button type="submit">` sends the form.
- **Real-world analogy:** A **paper application form** at a bank. Each printed question is a `<label>`, each blank box is an `<input>`, and handing it to the clerk is clicking `<button type="submit">`.
- **Diagram (Form Flow):**

```mermaid
flowchart LR
    User["User fills inputs"] --> Click["Clicks Submit button"]
    Click --> Validate{"HTML checks required / email"}
    Validate -->|Invalid| Warn["Browser shows error bubble"]
    Validate -->|Valid| Submit["Form data ready to send"]
```

- **Runnable code example (Login Form):**

```html
<form action="/login" method="post">
  <div>
    <label for="email">Email address</label>
    <input
      id="email"
      name="email"
      type="email"
      placeholder="alex@example.com"
      required
    />
  </div>

  <div>
    <label for="password">Password</label>
    <input
      id="password"
      name="password"
      type="password"
      minlength="6"
      required
    />
  </div>

  <button type="submit">Log In</button>
</form>
```

- **Expected output:** Two labeled input boxes (the password hides letters as dots `••••••`) and a **Log In** button. Clicking **Log In** with an empty box or invalid email shows a built-in browser warning.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `<form action="/login" method="post">` | Wraps all inputs. `action` is the destination URL; `method="post"` sends data safely in the request body (not visible in the URL). |
| `<div>...</div>` | Generic box grouping each label+input pair neatly. |
| `<label for="email">` | Clickable label linked to the input with `id="email"`. |
| `id="email"` | Connects this input to its `<label>`. |
| `name="email"` | The key name used when form data is submitted (e.g., `email=alex@example.com`). |
| `type="email"` | Checks that the text looks like an email (has `@`). |
| `placeholder="..."` | Faint hint text inside the empty box (NOT a replacement for `<label>`!). |
| `required` | Boolean attribute (needs no value) preventing submit if empty. |
| `minlength="6"` | Requires at least 6 characters for the password. |
| `<button type="submit">` | Submits the form when clicked (or when pressing Enter). |

</details>

- **Real-world use:** **Login form**, signup page, contact form, adding a task to a **todo list**, checkout in a **shopping cart**.
- **Common mistakes & fixes:**
  - *Mistake:* Using `placeholder` instead of `<label>`. → *Fix:* Always include a real `<label>` (placeholders disappear when typing and hurt screen readers).
  - *Mistake:* `for="userEmail"` does not match `id="email"`. → *Fix:* They must match **character for character** (case-sensitive).

---

### 4.9 Semantic Elements

- **Simple explanation:** **Semantic** means "meaningful." Instead of wrapping everything in generic `<div>` boxes, HTML5 gives named layout tags that explain each section's role.
- **Real-world analogy:** Labeling moving boxes **"Kitchen"**, **"Books"**, and **"Shoes"** instead of writing **"Box 1"**, **"Box 2"**, **"Box 3"** on every box.
- **Diagram (Semantic Page Layout):**

```mermaid
flowchart TD
    Header["header (Logo + site title)"]
    Header --> Nav["nav (Navigation links)"]
    Main["main (Unique page content)"]
    Main --> Article["article (Self-contained post/card)"]
    Main --> Aside["aside (Sidebar / extra info)"]
    Footer["footer (Copyright + links)"]
```

- **Runnable code example:**

```html
<header>
  <h1>DevNotes</h1>
  <nav aria-label="Main navigation">
    <a href="#articles">Articles</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<main id="articles">
  <article>
    <h2>Why Semantic HTML Matters</h2>
    <p>It helps screen readers and search engines understand your page.</p>
  </article>
</main>

<footer>
  <p>&copy; 2026 DevNotes</p>
</footer>
```

- **Expected output:** Visually looks like stacked plain text blocks (CSS styles them later!), but behind the scenes, browsers and screen readers immediately know which part is the header, menu, main article, and footer.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Tag | Meaning |
| --- | --- |
| `<header>` | Top area of a page or section (logo, title, intro). |
| `<nav>` | Group of navigation links. `aria-label` names the menu for screen readers. |
| `<main>` | The main unique content of the page (use **only one** per page). |
| `<article>` | Independent, reusable content (blog post, news story, product card). |
| `<footer>` | Bottom area (copyright, contact links). |
| `&copy;` | An HTML **entity** that displays the `©` copyright symbol. |

</details>

- **Real-world use:** Every professional website layout—news sites, dashboards, e-commerce pages, and React app shells.
- **Common mistakes & fixes:**
  - *Mistake:* Wrapping everything in `<div>` ("div soup"). → *Fix:* Use `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>` first; save `<div>` for styling wrappers.

---

### 4.10 Accessibility Basics

- **Simple explanation:** **Accessibility** (often shortened to **a11y**) means building websites that **everyone** can use—including people who use screen readers, keyboards only, or have low vision.
- **Real-world analogy:** Building a **wheelchair ramp** next to stairs. It is essential for wheelchair users and helpful for parents with strollers and delivery workers too.
- **Diagram:**

```mermaid
flowchart LR
    HTML["Clean Semantic HTML"] --> SR["Screen readers navigate easily"]
    HTML --> KB["Keyboard users (Tab / Enter)"]
    HTML --> SEO["Search engines rank better"]
```

- **Runnable code example (Keyboard & Screen-Reader Friendly Button):**

```html
<button type="button" aria-label="Close notification">
  &times;
</button>
```

- **Expected output:** A button showing `×`. A screen reader announces `"Close notification, button"` instead of confusingly saying `"times, button"`. A keyboard user can press `Tab` to reach it and `Enter`/`Space` to press it.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `<button>` | Real interactive button (automatically works with keyboard `Tab`, `Enter`, `Space`). |
| `type="button"` | Tells the browser this is a normal button, **not** a form submit button. |
| `aria-label="Close notification"` | Gives an invisible text label to screen readers when the visible button only shows an icon (`×`). |
| `&times;` | HTML entity for the `×` close symbol. |

</details>

- **Accessibility Quick Checklist:**
  - ✅ Use `<html lang="en">` (or your page language).
  - ✅ One `<h1>` per page; do not skip heading levels (`h1` → `h2` → `h3`).
  - ✅ Every `<img>` has descriptive `alt` (or `alt=""` if purely decorative).
  - ✅ Every form input has a matching `<label for="...">`.
  - ✅ Use `<button>` for actions and `<a>` for links (never clickable `<div>`s).

- **Common mistakes & fixes:**
  - *Mistake:* `<div onclick="...">Click me</div>`. → *Fix:* Keyboard users cannot Tab to a `<div>` or press Enter! Always use `<button>`.

---

## 5. Mini Project: Accessible Profile & Contact Page

Let's combine **everything** you learned into one complete page!

1. Inside `01-html-practice`, create **`profile.html`**.
2. Paste/type the code step by step (Header → About → Skills & Schedule → Contact Form → Footer):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Alex Rivera — Front-End Intern</title>
  </head>
  <body>
    <header>
      <h1>Alex Rivera</h1>
      <p>Front-End Developer Intern learning HTML, CSS, JS, and React.</p>
      <nav aria-label="Page sections">
        <ul>
          <li><a href="#about">About</a></li>
          <li><a href="#skills">Skills</a></li>
          <li><a href="#schedule">Schedule</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
    </header>

    <main>
      <section id="about">
        <h2>About Me</h2>
        <img
          src="https://via.placeholder.com/120"
          alt="Portrait placeholder for Alex Rivera"
          width="120"
          height="120"
        />
        <p>
          Hi! I am a fresher intern building my <strong>first websites</strong>
          with clean and <em>accessible</em> HTML.
        </p>
      </section>

      <section id="skills">
        <h2>Skills I Am Learning</h2>
        <ul>
          <li>HTML5 & Accessibility</li>
          <li>CSS3 Layout (Flexbox & Grid)</li>
          <li>JavaScript & DOM</li>
          <li>React & Vite</li>
        </ul>
      </section>

      <section id="schedule">
        <h2>Weekly Study Schedule</h2>
        <table>
          <caption>Current Learning Plan</caption>
          <thead>
            <tr>
              <th scope="col">Week</th>
              <th scope="col">Focus</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Week 1</td>
              <td>HTML Basics & Forms</td>
            </tr>
            <tr>
              <td>Week 2–3</td>
              <td>CSS Styling & Responsive Design</td>
            </tr>
          </tbody>
        </table>
      </section>

      <section id="contact">
        <h2>Contact Me</h2>
        <form action="#" method="post">
          <div>
            <label for="sender-name">Your Name</label>
            <input id="sender-name" name="name" type="text" required />
          </div>
          <div>
            <label for="sender-email">Your Email</label>
            <input id="sender-email" name="email" type="email" required />
          </div>
          <div>
            <label for="topic">Topic</label>
            <select id="topic" name="topic">
              <option value="feedback">Feedback</option>
              <option value="project">Project Question</option>
              <option value="other">Other</option>
            </select>
          </div>
          <div>
            <label for="message">Message</label>
            <textarea id="message" name="message" rows="4" required></textarea>
          </div>
          <button type="submit">Send Message</button>
        </form>
      </section>
    </main>

    <footer>
      <p>&copy; 2026 Alex Rivera. Built with semantic HTML5.</p>
    </footer>
  </body>
</html>
```

3. Right-click `profile.html` → **Open with Live Server**.
4. Test clicking the navigation links, pressing `Tab` through the form, and clicking **Send Message** with empty fields to verify validation.

---

## 6. Troubleshooting for HTML

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Image shows broken icon | Wrong `src` path, typo, or uppercase/lowercase mismatch. | Check exact filename and folder (`./images/photo.png`). |
| Page looks unstyled/old-fashioned | Missing `<!DOCTYPE html>` or CSS not added yet. | Add `<!DOCTYPE html>` on line 1. (We add styles in [02-css.md](./02-css.md)!) |
| Everything after a line turned bold or became a link | Forgot a closing tag like `</strong>` or `</a>`. | Check tags above that line and close the matching tag. |
| Clicking a `<label>` does not focus the input | `for` and `id` do not match. | Make sure `<label for="email">` matches `<input id="email">`. |
| Link opens local 404 error instead of external site | Missing `https://` in `href`. | Change `href="google.com"` to `href="https://google.com"`. |

For more help, see [05-troubleshooting.md](./05-troubleshooting.md).

---

## 7. Key Words, Cheat Sheet & 10 Interview Questions

### Key Words
- **HTML** — HyperText Markup Language for page structure.
- **Tag / Element** — Angle-bracket markers (`<p>...</p>`) defining content.
- **Attribute** — Extra info in an opening tag (`name="value"`).
- **Void tag** — Self-closing tag with no content (`<img>`, `<br>`, `<hr>`).
- **DOM** — The tree of elements the browser builds from HTML.
- **Semantic HTML** — Tags chosen for meaning (`<main>`, `<nav>`, `<article>`).
- **Accessibility (a11y)** — Making websites usable by everyone, including assistive tech.

### Quick-Revision Cheat Sheet
```html
<!DOCTYPE html>               <!-- Modern HTML5 -->
<h1>Title</h1>                <!-- Main heading (1 per page) -->
<p>Text</p>                   <!-- Paragraph -->
<a href="https://...">Link</a><!-- Hyperlink -->
<img src="..." alt="..." />   <!-- Image (always add alt) -->
<ul><li>Item</li></ul>        <!-- Bullet list -->
<ol><li>Step</li></ol>        <!-- Numbered list -->
<table><thead><tr><th>H</th></tr></thead><tbody><tr><td>D</td></tr></tbody></table>
<label for="x">Name</label><input id="x" type="text" required />
<button type="button">Click</button>
```

### 10 Interview Questions with Answers

1. **What does HTML stand for, and is it a programming language?**
   *Answer:* HyperText Markup Language. It is a **markup language**, not a programming language—it defines content structure, not logic.
2. **What is the purpose of `<!DOCTYPE html>`?**
   *Answer:* It tells the browser to render the page in modern HTML5 standards mode rather than legacy quirks mode.
3. **What is the difference between `<head>` and `<body>`?**
   *Answer:* `<head>` stores metadata and page info not shown on the canvas (`<meta>`, `<title>`, `<link>`). `<body>` holds all visible page content.
4. **What is the difference between a tag and an element?**
   *Answer:* A tag is just the marker (`<p>` or `</p>`). An element is the complete unit: opening tag + content + closing tag (`<p>Hello</p>`).
5. **Why is the `alt` attribute on `<img>` important?**
   *Answer:* It displays fallback text if the image fails to load, helps screen readers describe the image to visually impaired users, and helps search engines understand the image.
6. **What is semantic HTML? Give 3 examples.**
   *Answer:* Tags that describe the meaning/role of content instead of generic `<div>`s—for example `<header>`, `<nav>`, `<main>`, `<article>`, `<footer>`.
7. **When should you use `<a>` vs `<button>`?**
   *Answer:* Use `<a>` to **navigate** to another page/URL/section. Use `<button>` to **perform an action** (submit a form, open a modal, delete an item).
8. **What is the difference between `<ul>` and `<ol>`?**
   *Answer:* `<ul>` is an unordered (bullet) list where order does not matter. `<ol>` is an ordered (numbered) list where sequence matters.
9. **How do you connect a `<label>` to an `<input>`?**
   *Answer:* Give the `<label>` a `for` attribute matching the exact `id` of the `<input>`.
10. **What are `target="_blank"` and `rel="noopener noreferrer"` used for?**
    *Answer:* `target="_blank"` opens a link in a new tab; `rel="noopener noreferrer"` prevents the new tab from accessing the original page window (security best practice).

---

**Ready to make pages look great?** Continue to [02-css.md — CSS Notes →](./02-css.md)
