# 02 — CSS (Cascading Style Sheets)

If HTML is the skeleton of a house, **CSS** is the paint, flooring, lighting, and furniture layout. It controls how your webpage **looks** on phones, tablets, and desktops.

**Navigation:** [← 01-html.md](./01-html.md) | [Course Home](./README.md) | [Next: 03-javascript.md →](./03-javascript.md)

> [!NOTE]
> **Testing note:** CSS examples in this file are standard, browser-ready code. They were **not** rendered in a headless browser in this environment—open them with **Live Server** in Chrome/Edge/Firefox to inspect the visual output.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Setup: Linking Your First Stylesheet](#2-setup-linking-your-first-stylesheet)
3. [Learning Objectives](#3-learning-objectives)
4. [Core Concepts (Easiest to Hardest)](#4-core-concepts-easiest-to-hardest)
   - [4.1 Selectors](#41-selectors)
   - [4.2 Cascade, Inheritance, and Specificity](#42-cascade-inheritance-and-specificity)
   - [4.3 Colors and Typography](#43-colors-and-typography)
   - [4.4 Units (`px`, `%`, `em`, `rem`, `vw`, `vh`)](#44-units-px--em-rem-vw-vh)
   - [4.5 The Box Model](#45-the-box-model)
   - [4.6 Display (`block`, `inline`, `inline-block`, `none`)](#46-display-block-inline-inline-block-none)
   - [4.7 Position (`static`, `relative`, `absolute`, `fixed`, `sticky`)](#47-position-static-relative-absolute-fixed-sticky)
   - [4.8 Flexbox](#48-flexbox)
   - [4.9 CSS Grid](#49-css-grid)
   - [4.10 Responsive Design & Media Queries](#410-responsive-design--media-queries)
   - [4.11 Transitions](#411-transitions)
5. [Mini Project: Responsive Profile Card & Team Showcase](#5-mini-project-responsive-profile-card--team-showcase)
6. [Troubleshooting for CSS](#6-troubleshooting-for-css)
7. [Key Words, Cheat Sheet & 10 Interview Questions](#7-key-words-cheat-sheet--10-interview-questions)

---

## 1. Introduction

- **What it is:** **CSS** stands for *Cascading Style Sheets*. It is a styling language that sets colors, fonts, spacing, sizes, layouts, and smooth animations for HTML elements.
- **Why it exists:** Writing styles directly inside every HTML tag would be messy and impossible to maintain. CSS keeps **content** (HTML) separate from **presentation** (CSS), so one `.css` file can restyle an entire 100-page website in seconds.
- **Where it is used:** Every website, web app, and React app you see.

Three ways to add CSS to HTML:
1. **Inline** (`<p style="color: red;">`) — quick test only; avoid in real projects.
2. **Internal** (`<style>...</style>` inside `<head>`) — okay for tiny single-file demos.
3. **External** (`<link rel="stylesheet" href="./styles.css" />`) — **best practice!** Clean, reusable, cached by browsers.

---

## 2. Setup: Linking Your First Stylesheet

1. Inside `web-learning`, create a folder named `02-css-practice`.
2. Create two files inside it: **`index.html`** and **`styles.css`**.
3. Put this in **`index.html`**:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>CSS Practice</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
    <h1 class="title">Hello, CSS!</h1>
    <p>Styling makes the web friendly.</p>
  </body>
</html>
```

4. Put this in **`styles.css`**:

```css
h1 {
  color: #2563eb;
  font-family: Arial, sans-serif;
}
```

5. Open `index.html` with **Live Server**.
6. **Check that it works:** **Hello, CSS!** should turn bright blue in a clean sans-serif font.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| File | Code | Meaning |
| --- | --- | --- |
| `index.html` | `<link rel="stylesheet" href="./styles.css" />` | Connects the external CSS file (`rel` = relationship, `href` = file path in the same folder). |
| `styles.css` | `h1` | **Selector** — picks which HTML element(s) to style. |
| `styles.css` | `{ ... }` | **Declaration block** — holds all style rules for the selector. |
| `styles.css` | `color: #2563eb;` | **Property** (`color`) `:` **Value** (`#2563eb` blue) ending with `;`. |
| `styles.css` | `font-family: Arial, sans-serif;` | Uses Arial; if missing, falls back to any clean sans-serif font. |

</details>

---

## 3. Learning Objectives

By the end of this file, you will be able to:
- Target elements cleanly with selectors and predict which rule wins (cascade & specificity).
- Use colors, fonts, units, and the **Box Model** (`box-sizing: border-box`).
- Control flow and overlays with `display` and `position`.
- Build modern 1D and 2D layouts with **Flexbox** and **CSS Grid**.
- Make pages responsive on mobile and desktop using media queries.
- Add smooth hover effects using CSS transitions.

---

## 4. Core Concepts (Easiest to Hardest)

### 4.1 Selectors

- **Simple explanation:** A **selector** tells CSS *which* HTML element(s) to style.
  - Element selector: `p` (all `<p>` tags)
  - Class selector: `.card` (reusable — any element with `class="card"`)
  - ID selector: `#header` (unique — element with `id="header"`)
  - Grouping: `h1, h2` (both)
  - Descendant: `.card p` (`<p>` inside `.card`)
  - Pseudo-class: `button:hover` (when mouse hovers over a button)
- **Real-world analogy:** Addressing envelopes: **"All houses"** (element), **"Members of the Blue Club"** (class `.blue`), **"123 Main Street"** (unique ID `#main-123`).
- **Diagram:**

```mermaid
flowchart LR
    Elem["Element: p"] --> AllP["Styles every &lt;p&gt;"]
    Cls["Class: .btn"] --> AllBtn["Styles every class='btn'"]
    Id["ID: #hero"] --> One["Styles unique id='hero'"]
    Pseudo["Pseudo: .btn:hover"] --> Hover["Styles only while hovered"]
```

- **Runnable code example:**

```css
p {
  color: #334155;
}

.highlight {
  background-color: #fef08a;
  padding: 4px 8px;
}

#main-title {
  color: #0f172a;
}

.highlight:hover {
  background-color: #fde047;
}
```

- **Expected output:** Paragraphs are dark slate; elements with `class="highlight"` have a soft yellow background that deepens on hover; `#main-title` is near-black.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Selector | Meaning |
| --- | --- |
| `p` | Selects all `<p>` elements. |
| `.highlight` | Dot (`.`) means **class** — matches `class="highlight"`. |
| `#main-title` | Hash (`#`) means **ID** — matches `id="main-title"`. |
| `.highlight:hover` | Colon (`:`) adds a **state** — applies only while the user's mouse is over `.highlight`. |

</details>

- **Real-world use:** `.btn` styles every button in a **shopping cart** or **login form** consistently; `.btn:hover` gives interactive feedback.
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting the dot `.` before a class name (writing `card` instead of `.card`). → *Fix:* Browser looks for a `<card>` HTML tag! Always start classes with `.` and IDs with `#`.

---

### 4.2 Cascade, Inheritance, and Specificity

- **Simple explanation:** When two CSS rules target the same element, CSS resolves the fight using three ideas:
  1. **Specificity (strength):** More specific selector wins: `inline style` > `#id` > `.class` > `element`.
  2. **Source order (Cascade):** If specificity is equal, the rule written **later** in the file wins.
  3. **Inheritance:** Some properties (like `color` and `font-family`) automatically pass down from parent to child.
- **Real-world analogy:** A **tie-breaker rulebook**. A captain's specific order (`#id`) beats a team rule (`.class`), which beats a general suggestion (`element`). If two teammates give equal orders, the **latest** one wins.
- **Diagram (Which Rule Wins?):**

```mermaid
flowchart TD
    Q1{"Inline style on tag?"} -->|Yes| W1["Inline style wins"]
    Q1 -->|No| Q2{"ID selector (#id)?"}
    Q2 -->|Yes| W2["Highest ID count wins"]
    Q2 -->|No| Q3{"Class / pseudo (.cls)?"}
    Q3 -->|Yes| W3["Highest class count wins"]
    Q3 -->|No| W4["Element selector / later line wins"]
```

- **Runnable code example:**

```css
p {
  color: gray;     /* Low specificity (0,0,1) */
}

.note {
  color: blue;     /* Medium specificity (0,1,0) -> beats p */
}

.note {
  color: green;    /* Same specificity, written LATER -> wins! */
}
```

- **Expected output:** `<p class="note">Hello</p>` renders **green** (not gray or blue).

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Rule | Specificity Score `(ID, Class, Element)` | Result |
| --- | --- | --- |
| `p { color: gray; }` | `(0, 0, 1)` | Loses to `.note`. |
| `.note { color: blue; }` | `(0, 1, 0)` | Beats `p`, but overwritten by later `.note`. |
| `.note { color: green; }` | `(0, 1, 0)` | **Wins** because it comes last with the same score. |

</details>

- **Real-world use:** Knowing specificity stops you from fighting styles in a large **React** app or dashboard.
- **Common mistakes & fixes:**
  - *Mistake:* Overusing `!important` to force styles. → *Fix:* Prefer clean class selectors instead; `!important` makes debugging painful later.

---

### 4.3 Colors and Typography

- **Simple explanation:**
  - **Colors:** Can be written as named (`red`), **hex** (`#2563eb`), **RGB** (`rgb(37, 99, 235)`), or **HSL** (`hsl(221, 83%, 53%)`). Add transparency with `rgba(..., 0.5)`.
  - **Typography:** Controls text look with `font-family`, `font-size`, `font-weight` (thickness), `line-height` (breathing room between lines), and `text-align`.
- **Real-world analogy:** Picking ink color, pen size, and neat handwriting spacing for a poster.
- **Diagram:**

```mermaid
flowchart LR
    Color["Color Formats"] --> Hex["Hex: #2563eb"]
    Color --> RGB["RGB: rgb(37, 99, 235)"]
    Color --> HSL["HSL: hsl(221, 83%, 53%)"]
    Color --> Alpha["Transparent: rgba(0, 0, 0, 0.5)"]
```

- **Runnable code example:**

```css
body {
  font-family: system-ui, -apple-system, sans-serif;
  color: #1e293b;
  background-color: #f8fafc;
  line-height: 1.6;
}

.heading {
  font-size: 2rem;
  font-weight: 700;
  color: #0f172a;
}
```

- **Expected output:** Clean modern system font, soft light-gray background, dark readable text with comfortable line spacing, and a bold large heading.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Property | Value | Meaning |
| --- | --- | --- |
| `font-family` | `system-ui, -apple-system, sans-serif` | Uses the device's crisp default font, with safe fallbacks. |
| `color` | `#1e293b` | Dark slate text color (high contrast against light background). |
| `background-color` | `#f8fafc` | Very light gray-white page background. |
| `line-height` | `1.6` | Space between lines is 1.6× the font size (easy to read!). |
| `font-size` | `2rem` | Twice the root font size (typically `32px`). |
| `font-weight` | `700` | Bold text (`400` is normal, `700` is bold). |

</details>

- **Real-world use:** Readable articles, sharp headings on a **profile card**, muted helper text on a **login form**.
- **Common mistakes & fixes:**
  - *Mistake:* Light gray text on a white background (hard to read). → *Fix:* Keep strong contrast between text and background.

---

### 4.4 Units (`px`, `%`, `em`, `rem`, `vw`, `vh`)

- **Simple explanation:** Units measure sizes and spacing.
  - `px` (pixels): fixed size. Good for thin borders (`1px`).
  - `%` (percent): relative to the **parent** element's size.
  - `rem`: relative to the **root `<html>` font size** (default `16px`, so `1rem = 16px`). Best for font sizes and spacing!
  - `em`: relative to the **current element's** font size.
  - `vw` / `vh`: percentage of the browser **viewport** width / height (`100vh` = full screen height).
- **Real-world analogy:** `px` is a fixed **wooden ruler** (always 1 cm). `rem` and `%` are **elastic bands** that scale smoothly when a user zooms in or opens a phone screen.
- **Diagram:**

```mermaid
flowchart TD
    Root["html (default 16px)"] -->|"1.5rem = 24px"| H2["h2 font-size"]
    Parent["Parent box (width: 400px)"] -->|"width: 50% = 200px"| Child["Child box"]
    Screen["Browser viewport (height: 800px)"] -->|"min-height: 100vh = 800px"| Hero["Full-height hero"]
```

- **Runnable code example:**

```css
.container {
  width: 90%;
  max-width: 960px;
  padding: 1.5rem;
  border: 1px solid #cbd5e1;
}

.hero {
  min-height: 50vh;
}
```

- **Expected output:** A bordered box taking 90% of screen width (never wider than `960px`) with comfortable `24px` inner padding (`1.5 × 16px`). `.hero` is at least half the viewport height tall.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Declaration | Meaning |
| --- | --- |
| `width: 90%;` | Shrinks smoothly on small phones (leaves 5% breathing room each side). |
| `max-width: 960px;` | Stops stretching too wide on huge desktop monitors. |
| `padding: 1.5rem;` | Inner space equal to 1.5 × root font size (`24px`). |
| `border: 1px solid #cbd5e1;` | Thin 1-pixel solid light-gray outline. |
| `min-height: 50vh;` | At least 50% of the visible screen height. |

</details>

- **Real-world use:** Every centered page container (`width: 90%; max-width: 1100px; margin: 0 auto;`).
- **Common mistakes & fixes:**
  - *Mistake:* Setting fixed `width: 1200px` on a card. → *Fix:* Causes horizontal scrolling on phones! Use `width: 100%; max-width: 1200px;`.

---

### 4.5 The Box Model

- **Simple explanation:** Every single HTML element is a rectangular **box** made of 4 layers (inside → outside):
  1. **Content:** The text or image inside.
  2. **Padding:** Breathing room *inside* the border.
  3. **Border:** The visible line around the box.
  4. **Margin:** Space *outside* the border pushing other boxes away.
- **Real-world analogy:** A **framed painting on a wall**. The painting is **content**, the white mat inside the frame is **padding**, the wooden frame is **border**, and the empty wall space before the next painting is **margin**.
- **Diagram (Box Model):**

```mermaid
flowchart TD
    Margin["Margin (Space outside border)"] --> Border["Border (Visible frame)"]
    Border --> Padding["Padding (Space inside frame)"]
    Padding --> Content["Content (Text / Image)"]
```

- **Runnable code example:**

```css
* {
  box-sizing: border-box;
}

.card {
  width: 280px;
  padding: 20px;
  border: 2px solid #cbd5e1;
  margin: 16px;
}
```

- **Expected output:** A card whose **total visible width is exactly `280px`** (because `box-sizing: border-box` includes padding and border inside `width`!).

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `*` | **Universal selector** — selects every element on the page. |
| `box-sizing: border-box;` | **Golden CSS rule!** Makes `width` include padding + border so boxes never unexpectedly grow wider. |
| `width: 280px;` | Exact width of the card. |
| `padding: 20px;` | 20px cushion inside the border on all 4 sides. |
| `border: 2px solid #cbd5e1;` | 2px solid border line. |
| `margin: 16px;` | 16px outer gap separating it from neighboring elements. |

</details>

- **Real-world use:** Every **profile card**, button, modal, and **shopping cart** item uses the box model.
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting `box-sizing: border-box;`. → *Fix:* Without it, `width: 280px + padding: 20px×2 + border: 2px×2` silently becomes `324px` and breaks layouts!

---

### 4.6 Display (`block`, `inline`, `inline-block`, `none`)

- **Simple explanation:** `display` controls how a box sits next to other elements:
  - `block`: starts on a **new line**, stretches full width (`<div>`, `<p>`, `<h1>`).
  - `inline`: sits **side by side** inside text; ignores `width`/`height` (`<span>`, `<a>`, `<strong>`).
  - `inline-block`: sits side by side **and** respects `width`, `height`, `padding`, `margin`.
  - `none`: completely **hides** the element (takes zero space).
- **Real-world analogy:** `block` = **moving boxes stacked on a floor**. `inline` = **words on a notebook line**. `inline-block` = **sticky notes lined up cleanly**.
- **Diagram:**

```mermaid
flowchart TD
    B["display: block (Full width, new line)"]
    I["display: inline (Flows with text, no width/height)"]
    IB["display: inline-block (Flows inline + respects width/height)"]
    N["display: none (Hidden completely)"]
```

- **Runnable code example:**

```css
.badge {
  display: inline-block;
  padding: 4px 10px;
  background-color: #dbeafe;
  color: #1d4ed8;
  border-radius: 999px;
}

.hidden {
  display: none;
}
```

- **Expected output:** Small pill-shaped blue badges (like `React`, `CSS`) sit neatly side by side; any element with class `hidden` disappears completely.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Declaration | Meaning |
| --- | --- |
| `display: inline-block;` | Lets the badge stay on the same line as neighbors while obeying `padding`. |
| `padding: 4px 10px;` | First value = top/bottom (`4px`), second = left/right (`10px`). |
| `border-radius: 999px;` | Very large radius turns corners into a smooth pill shape. |
| `display: none;` | Removes the element from visual layout (used for dropdowns/modals). |

</details>

- **Real-world use:** Skill badges on a **profile card**, hiding a mobile menu on desktop.
- **Common mistakes & fixes:**
  - *Mistake:* Trying to set `width: 100px` on a `<span>` and wondering why nothing changes. → *Fix:* `<span>` is `inline` by default—add `display: inline-block;` or `block`.

---

### 4.7 Position (`static`, `relative`, `absolute`, `fixed`, `sticky`)

- **Simple explanation:** `position` moves elements out of normal page flow:
  - `static`: default (normal flow).
  - `relative`: stays in flow, acts as the **anchor** for `absolute` children.
  - `absolute`: floats inside the nearest `relative` parent (great for corner badges).
  - `fixed`: pinned to the **browser screen** even when scrolling (chat widget, top bar).
  - `sticky`: scrolls normally, then **sticks** at the top once it hits `top: 0`.
  - `z-index`: controls which overlapping box sits on top (higher number = closer to you).
- **Real-world analogy:** `sticky` = a **bookmark tab** that sticks to the top of the page. `absolute` = a **"NEW" sticker** placed in the top-right corner of a product card.
- **Diagram:**

```mermaid
flowchart TD
    Parent["Card (position: relative)"] --> Badge["Badge (position: absolute; top: 8px; right: 8px)"]
    Viewport["Browser Window"] --> Fixed["Navbar / Chat Button (position: fixed)"]
```

- **Runnable code example:**

```css
.product-card {
  position: relative;
  width: 240px;
  padding: 16px;
  border: 1px solid #e2e8f0;
}

.sale-badge {
  position: absolute;
  top: 8px;
  right: 8px;
  background-color: #ef4444;
  color: white;
  padding: 2px 8px;
  font-size: 0.75rem;
}
```

- **Expected output:** A red `SALE` badge sits neatly pinned in the **top-right corner** inside `.product-card`.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Meaning |
| --- | --- |
| `position: relative;` | Turns `.product-card` into the coordinate box for `.sale-badge`. |
| `position: absolute;` | Pulls `.sale-badge` out of normal text flow so you can pin it. |
| `top: 8px; right: 8px;` | Places it 8px from the top and 8px from the right edge of `.product-card`. |
| `font-size: 0.75rem;` | Small crisp text (`12px`). |

</details>

- **Real-world use:** Notification count dots, **"SALE"** stickers in a **shopping cart**, sticky header navbars.
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting `position: relative` on the parent. → *Fix:* The `absolute` badge flies off to the corner of the entire webpage!

---

### 4.8 Flexbox

- **Simple explanation:** **Flexbox** (`display: flex`) is the easiest way to align items in **one direction** (a single **row** OR a single **column**).
  - `flex-direction`: `row` (default, horizontal) or `column` (vertical).
  - `justify-content`: aligns items along the **main axis** (`flex-start`, `center`, `space-between`).
  - `align-items`: aligns items along the **cross axis** (`stretch`, `center`, `flex-start`).
  - `gap`: clean spacing between items.
  - `flex-wrap: wrap`: lets items drop onto a new line when the screen is narrow.
- **Real-world analogy:** Arranging **books on a single shelf**—pushing them all left, centering them, or spacing them evenly across the shelf.
- **Diagram (Flexbox Axes):**

```mermaid
flowchart LR
    Container["Flex Container (display: flex; flex-direction: row)"] --> A["Item 1"]
    Container --> B["Item 2"]
    Container --> C["Item 3"]
```
*(In `row` mode: `justify-content` moves left↔right; `align-items` moves up↕down.)*

- **Runnable code example (Navbar):**

```css
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: #0f172a;
  color: white;
}

.nav-links {
  display: flex;
  gap: 1.5rem;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

- **Expected output:** Logo on the far left, navigation links cleanly spaced in a horizontal row on the far right, all vertically centered.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Property | Value | Meaning |
| --- | --- | --- |
| `display: flex;` | — | Turns the element into a Flexbox container (direct children become flex items). |
| `justify-content` | `space-between` | Pushes logo to the left edge and links to the right edge. |
| `align-items` | `center` | Centers logo and links vertically on the same middle line. |
| `gap` | `1.5rem` | Adds clean space **between** links (no awkward outer margin!). |
| `list-style: none;` | — | Removes bullet dots from `<ul>`. |

</details>

- **Real-world use:** Navbars, centering a **login form** on screen (`justify-content: center; align-items: center;`), button groups, **todo list** rows.
- **Common mistakes & fixes:**
  - *Mistake:* Putting `justify-content` on a child item instead of the parent container. → *Fix:* `display: flex`, `justify-content`, `align-items`, and `gap` go on the **parent**.

---

### 4.9 CSS Grid

- **Simple explanation:** **CSS Grid** (`display: grid`) arranges items in **two dimensions** (**rows AND columns** at the same time).
  - `grid-template-columns`: defines column count/sizes (`repeat(3, 1fr)` = 3 equal columns).
  - `1fr` (*fraction unit*): means "1 equal share of available space."
  - `gap`: spacing between rows and columns.
  - `auto-fit` + `minmax()`: automatically wraps cards cleanly on any screen size!
- **Real-world analogy:** A **calendar grid** or **photo gallery wall** with neat rows and columns.
- **Diagram:**

```mermaid
flowchart TD
    Grid["Grid Container: repeat(3, 1fr)"] --> R1["Row 1: Col 1 (1fr) | Col 2 (1fr) | Col 3 (1fr)"]
    Grid --> R2["Row 2: Col 1 (1fr) | Col 2 (1fr) | Col 3 (1fr)"]
```

- **Runnable code example (Responsive Card Grid):**

```css
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 1.5rem;
}
```

- **Expected output:** Cards fill the width evenly. On desktop you see 3–4 cards per row; on a phone they automatically stack into 1 column—**zero extra media queries needed!**

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `display: grid;` | Turns `.card-grid` into a 2D grid container. |
| `grid-template-columns:` | Defines the columns. |
| `repeat(auto-fit, ...)` | Fits as many columns as will comfortably fit on one row. |
| `minmax(240px, 1fr)` | Each column is at least `240px` wide, and grows equally (`1fr`) to fill leftover space. |
| `gap: 1.5rem;` | Equal space between all rows and columns. |

</details>

- **Real-world use:** Product grids in a **shopping cart** store, team showcase of **profile cards**, dashboard widgets.
- **Common mistakes & fixes:**
  - *Mistake:* Using Grid for a tiny row of 2 buttons where Flexbox is simpler. → *Rule of thumb:* **Flexbox = 1D** (row OR column). **Grid = 2D** (rows AND columns).

---

### 4.10 Responsive Design & Media Queries

- **Simple explanation:** **Responsive design** makes your site look great on **every screen size** (phones, tablets, laptops).
  - **Mobile-first approach:** Write clean stacked styles for small phones **first**, then use `@media (min-width: ...)` to enhance for tablets and desktops.
  - Requires `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` in your HTML `<head>`.
- **Real-world analogy:** Water taking the shape of a small glass, a bowl, or a wide tank.
- **Diagram (Breakpoints):**

```mermaid
flowchart LR
    Mobile["Phone (< 640px): 1 column stacked"] -->|"@media (min-width: 640px)"| Tablet["Tablet (640px+): 2 columns"]
    Tablet -->|"@media (min-width: 1024px)"| Desktop["Desktop (1024px+): 3 columns"]
```

- **Runnable code example:**

```css
.layout {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

@media (min-width: 768px) {
  .layout {
    flex-direction: row;
  }
}
```

- **Expected output:** Below `768px` (phones), items stack vertically. At `768px` and wider (tablets/laptops), items sit side by side in a row.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | Meaning |
| --- | --- |
| `flex-direction: column;` | Default mobile-first layout (stacked vertically). |
| `@media` | Starts a **media query** (conditional CSS rule). |
| `(min-width: 768px)` | Condition: applies **only** when the browser screen is `768px` wide or wider. |
| `flex-direction: row;` | Switches layout to side-by-side on larger screens. |

</details>

- **Real-world use:** Every modern website (menus, checkout pages, dashboards).
- **Common mistakes & fixes:**
  - *Mistake:* Forgetting the viewport `<meta>` tag in HTML. → *Fix:* Phones will zoom way out like a tiny desktop page!

---

### 4.11 Transitions

- **Simple explanation:** A **transition** smoothly animates a CSS change over time (like a button gently darkening or lifting slightly when hovered) instead of snapping instantly.
- **Real-world analogy:** A **dimmer switch** smoothly fading lights on/off instead of a loud instant click.
- **Diagram:**

```mermaid
flowchart LR
    Normal["Default state (transform: translateY(0))"] -->|"transition: 0.2s ease"| Hover["Hover state (transform: translateY(-4px))"]
```

- **Runnable code example:**

```css
.button {
  background-color: #2563eb;
  color: white;
  padding: 0.75rem 1.25rem;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s ease, transform 0.2s ease;
}

.button:hover {
  background-color: #1d4ed8;
  transform: translateY(-2px);
}
```

- **Expected output:** Hovering over the button smoothly darkens its blue color and gently lifts it up by `2px` over `0.2` seconds.

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Declaration | Meaning |
| --- | --- |
| `border: none;` | Removes default ugly browser button outline. |
| `cursor: pointer;` | Changes mouse arrow into a clickable hand icon. |
| `transition:` | Always put `transition` on the **default** state (so it animates smoothly both in AND out!). |
| `background-color 0.2s ease` | Animates color change over 0.2 seconds with a natural speed curve (`ease`). |
| `transform: translateY(-2px);` | Moves the button `2px` upward without disturbing surrounding layout. |

</details>

- **Real-world use:** Interactive buttons, lifting **profile cards** on hover, smooth **todo list** checkboxes.
- **Common mistakes & fixes:**
  - *Mistake:* Putting `transition` only inside `:hover`. → *Fix:* Smooth on mouse-enter, harsh snap on mouse-leave! Put `transition` on the base `.button`.

---

## 5. Mini Project: Responsive Profile Card & Team Showcase

Inside `02-css-practice`, replace `index.html` and `styles.css` with the files below, then open `index.html` with **Live Server**.

**`index.html`:**
```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Intern Team Showcase</title>
    <link rel="stylesheet" href="./styles.css" />
  </head>
  <body>
    <header class="site-header">
      <h1>Meet Our Intern Team</h1>
      <p>Learning HTML, CSS, JavaScript, and React together.</p>
    </header>

    <main class="team-grid">
      <article class="profile-card">
        <span class="role-badge">HTML/CSS</span>
        <h2>Alex Rivera</h2>
        <p>Loves clean semantic markup and responsive layouts.</p>
      </article>

      <article class="profile-card">
        <span class="role-badge">JavaScript</span>
        <h2>Priya Nair</h2>
        <p>Building interactive todo lists and exploring APIs.</p>
      </article>

      <article class="profile-card">
        <span class="role-badge">React</span>
        <h2>Sam Chen</h2>
        <p>Creating reusable UI components with Vite and React.</p>
      </article>
    </main>
  </body>
</html>
```

**`styles.css`:**
```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #f1f5f9;
  color: #0f172a;
  line-height: 1.6;
}

.site-header {
  text-align: center;
  padding: 3rem 1.5rem 2rem;
}

.team-grid {
  width: 90%;
  max-width: 1000px;
  margin: 0 auto 3rem;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}

.profile-card {
  position: relative;
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 2.25rem 1.5rem 1.5rem;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.profile-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 12px 24px rgba(15, 23, 42, 0.08);
}

.role-badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background-color: #dbeafe;
  color: #1d4ed8;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 0.25rem 0.65rem;
  border-radius: 999px;
}
```

**Test it:** Resize your browser window from narrow (phone width) to wide (desktop width) and hover over each card!

---

## 6. Troubleshooting for CSS

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| CSS file changes do not show up | Wrong path in `<link href="...">` or forgot to save. | Check exact filename (`styles.css`), save, and hard refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`). |
| One rule is ignored | Higher specificity rule is overriding it, or missing semicolon `;`. | Inspect the element in DevTools → **Styles** tab to see crossed-out rules. |
| Element width is bigger than I set | Missing `box-sizing: border-box;`. | Add `*, *::before, *::after { box-sizing: border-box; }` at the top. |
| `position: absolute` child jumps to page corner | Parent forgot `position: relative;`. | Add `position: relative;` on the parent card/box. |
| Page scrolls sideways on phone | Fixed large `width` (like `900px`). | Use `width: 100%; max-width: 900px;`. |

For more help, see [05-troubleshooting.md](./05-troubleshooting.md).

---

## 7. Key Words, Cheat Sheet & 10 Interview Questions

### Key Words
- **Selector** — Pattern that targets HTML elements (`p`, `.card`, `#id`).
- **Specificity** — Score deciding which conflicting CSS rule wins.
- **Box Model** — Content + Padding + Border + Margin.
- **Flexbox** — One-dimensional layout (row OR column).
- **CSS Grid** — Two-dimensional layout (rows AND columns).
- **Media Query** — Rule that applies only at certain screen widths.
- **Transition** — Smooth animation between two CSS states.

### Quick-Revision Cheat Sheet
```css
* { box-sizing: border-box; }
.flex-center { display: flex; justify-content: center; align-items: center; gap: 1rem; }
.grid-auto { display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1rem; }
@media (min-width: 768px) { /* tablet & desktop styles */ }
.card { transition: transform 0.2s ease; }
.card:hover { transform: translateY(-4px); }
```

### 10 Interview Questions with Answers

1. **What is the CSS Box Model?**
   *Answer:* Every element is a rectangular box made of four layers from inside out: `content`, `padding`, `border`, and `margin`.
2. **What does `box-sizing: border-box` do?**
   *Answer:* It makes `width` and `height` include padding and border, preventing boxes from unexpectedly growing larger than declared.
3. **Explain the difference between `class` (`.`) and `id` (`#`) selectors.**
   *Answer:* Classes can be reused on many elements. IDs must be unique (one per page) and have higher specificity than classes.
4. **How does CSS decide which rule wins when two rules conflict?**
   *Answer:* By specificity (`inline > #id > .class > element`). If specificity is equal, the rule written later in the CSS file wins (the cascade).
5. **What is the difference between `px`, `em`, and `rem`?**
   *Answer:* `px` is fixed pixels. `em` scales relative to the element's own font size. `rem` scales relative to the root `<html>` font size (easier to keep consistent).
6. **When should you use Flexbox vs CSS Grid?**
   *Answer:* Flexbox is best for **1D** layouts (a single row or column, like a navbar). CSS Grid is best for **2D** layouts (rows and columns together, like a card gallery).
7. **What is the difference between `position: relative` and `position: absolute`?**
   *Answer:* `relative` keeps the element in normal document flow and serves as an anchor for children. `absolute` removes the element from flow and positions it inside its nearest positioned ancestor.
8. **What does `display: none` do compared to `visibility: hidden`?**
   *Answer:* `display: none` hides the element **and** removes the space it took up. `visibility: hidden` hides it visually while keeping its empty space reserved.
9. **What is mobile-first responsive design?**
   *Answer:* Writing default CSS for small mobile screens first, then adding `@media (min-width: ...)` rules to progressively enhance layouts for tablets and desktops.
10. **Why should `transition` be placed on the normal state instead of `:hover`?**
    *Answer:* Putting `transition` on the base selector animates smoothly both when hovering **in** and when moving the mouse **out**.

---

**Ready to bring your pages to life with logic and interactivity?** Continue to [03-javascript.md — JavaScript Notes →](./03-javascript.md)
