# 00 — Development Environment Setup

Before you write your first line of code, you need a clean set of tools on your computer. Follow every section slowly from top to bottom. If you see an error, jump to [Quick Setup Troubleshooting](#quick-setup-troubleshooting) or [05-troubleshooting.md](./05-troubleshooting.md).

**Navigation:** [← Course Home (README.md)](./README.md) | [Next: 01-html.md →](./01-html.md)

---

## Table of Contents

- [What Tools You Are Installing (and Why)](#what-tools-you-are-installing-and-why)
- [Step 1: Install a Modern Web Browser](#step-1-install-a-modern-web-browser)
- [Step 2: Install Visual Studio Code (VS Code)](#step-2-install-visual-studio-code-vs-code)
- [Step 3: Install Essential VS Code Extensions](#step-3-install-essential-vs-code-extensions)
- [Step 4: Install Node.js (LTS)](#step-4-install-nodejs-lts)
- [Step 5: Install Git](#step-5-install-git)
- [Step 6: Terminal Basics (5 Commands You Actually Need)](#step-6-terminal-basics-5-commands-you-actually-need)
- [Step 7: Create Your Learning Folder & Final Check](#step-7-create-your-learning-folder--final-check)
- [Quick Setup Troubleshooting](#quick-setup-troubleshooting)

---

## What Tools You Are Installing (and Why)

A **tool** (or developer tool) is simply an app that helps you write, run, test, or save code.

| Tool | Plain-English Meaning | Real-World Analogy |
| --- | --- | --- |
| **Web Browser** (Chrome / Edge / Firefox) | Opens and displays websites you build. Includes **DevTools** (built-in inspection tools). | The stage where your finished play is performed. |
| **VS Code** | A free **code editor** (smart notepad for writing code with colors and helpful hints). | Your carpenter's workbench. |
| **Node.js (LTS)** | Lets your computer run JavaScript **outside** the browser and installs helper packages using **npm** (Node Package Manager). | The power outlet and hardware store for your workbench. |
| **Git** | A **version control** tool that saves snapshots of your code history so you can undo mistakes and work with teams. | A time machine with "Save Game" checkpoints. |
| **Terminal** | A text-based window where you type short commands to control folders and run tools. | Talking directly to your computer instead of clicking icons. |

```mermaid
flowchart LR
    VSCode["VS Code (Write code)"] --> Terminal["Terminal (Run commands)"]
    Terminal --> Node["Node.js + npm (Tools & packages)"]
    Terminal --> Git["Git (Save history)"]
    VSCode --> Browser["Browser + DevTools (View & debug)"]
```

> [!NOTE]
> **What does LTS mean?** **LTS** stands for *Long-Term Support*. It means that version is stable, tested, and receives bug/security updates for years. As of **December 2026**, the current Node.js Active LTS is **Node.js 26 (*Lithium*)**, and Vite requires Node.js `20.19+` or `22.12+`.

---

## Step 1: Install a Modern Web Browser

Use **Google Chrome**, **Microsoft Edge**, or **Mozilla Firefox**. Chrome is the most common choice in front-end teams.

- **Windows:** Download Chrome from [google.com/chrome](https://www.google.com/chrome/) and run the installer.
- **macOS:** Download Chrome from [google.com/chrome](https://www.google.com/chrome/), open the `.dmg` file, and drag Chrome into **Applications**.
- **Linux (Ubuntu/Debian):** Install Firefox (usually built-in) or download the `.deb` package from [google.com/chrome](https://www.google.com/chrome/) and install it via your software center or terminal:
  ```bash
  sudo apt update && sudo apt install -y firefox
  ```

### Verify DevTools Works
Open your browser and press:
- **Windows / Linux:** `F12` (or `Ctrl` + `Shift` + `I`)
- **macOS:** `Cmd` + `Option` + `I`

A panel called **DevTools** (Developer Tools) will open. Click the **Console** tab—this is where JavaScript messages and errors will appear later.

---

## Step 2: Install Visual Studio Code (VS Code)

Download VS Code from the official site: [code.visualstudio.com](https://code.visualstudio.com/).

### Windows
1. Click **Download for Windows**.
2. Run the installer (`VSCodeUserSetup-...exe`).
3. Accept the license agreement.
4. On the **Select Additional Tasks** screen, **check all** useful boxes:
   - ✅ Add "Open with Code" action to Windows Explorer file context menu
   - ✅ Add "Open with Code" action to Windows Explorer directory context menu
   - ✅ Add to `PATH` (very important—lets you run `code .` from the terminal)
5. Click **Install**, then **Finish**.

### macOS
1. Click **Download for macOS** (choose *Apple Silicon* for M1/M2/M3/M4 Macs, or *Intel* for older Macs).
2. Unzip the download if needed and drag **Visual Studio Code.app** into **Applications**.
3. Open VS Code, press `Cmd` + `Shift` + `P`, type `shell command`, and click **Shell Command: Install 'code' command in PATH**.

### Linux (Ubuntu / Debian)
1. Download the `.deb` file from [code.visualstudio.com](https://code.visualstudio.com/).
2. Open a terminal in your `Downloads` folder and run:
   ```bash
   sudo apt install ./code_*.deb
   ```

### Recommended VS Code Settings
Open VS Code Settings (`Ctrl` + `,` on Windows/Linux, `Cmd` + `,` on macOS) and turn on:
- **Auto Save:** `afterDelay` (saves your files automatically so you never forget before refreshing)
- **Format On Save:** checked (auto-cleans indentation when you save)
- **Word Wrap:** `on` (keeps long lines visible without horizontal scrolling)

---

## Step 3: Install Essential VS Code Extensions

An **extension** is a small add-on that gives VS Code extra superpowers. Click the **Extensions** icon on the left sidebar (four squares), search for each name below, and click **Install**:

| Extension Name | Publisher | Why It Helps Beginners |
| --- | --- | --- |
| **Live Server** | Ritwick Dey | Opens your HTML file in the browser and auto-refreshes every time you save. |
| **Prettier - Code formatter** | Prettier | Automatically formats messy HTML, CSS, JS, and React code neatly. |
| **ESLint** | Microsoft | Highlights JavaScript/React mistakes with red/yellow underlines before you run the app. |
| **ES7+ React/Redux/React-Native snippets** | dsznajder | Saves typing when writing React components later in [04-react.md](./04-react.md). |
| **Auto Rename Tag** | Jun Han | When you rename an opening HTML tag like `<div>`, it automatically renames the closing `</div>`. |

After installing **Prettier**, open Settings (`Ctrl`+`,` / `Cmd`+`,`), search for `Default Formatter`, and choose **Prettier - Code formatter**.

---

## Step 4: Install Node.js (LTS)

Go to [nodejs.org](https://nodejs.org/). Always click the button marked **LTS** (Long-Term Support, currently **Node.js 26 Lithium**).

### Windows
1. Download the **LTS** `.msi` installer.
2. Run it and keep the default options (make sure **Add to PATH** and **npm package manager** stay selected).
3. Click **Finish**, then **close and reopen** any open terminal windows.

### macOS
- **Option A (Easiest):** Download the **LTS** `.pkg` installer from [nodejs.org](https://nodejs.org/) and run it.
- **Option B (Homebrew users):** If you already have Homebrew installed, run:
  ```bash
  brew install node
  ```

### Linux (Ubuntu / Debian)
The default `apt install nodejs` can be very old. Use **nvm** (Node Version Manager) instead:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```
Close and reopen your terminal, then run:
```bash
nvm install --lts
nvm use --lts
```
*(If the `nvm` install URL version changes in the future, check [github.com/nvm-sh/nvm](https://github.com/nvm-sh/nvm) — **needs verification** if you see a 404.)*

### Verify Node.js and npm
Open a **new** terminal (in VS Code: menu **Terminal → New Terminal**) and run:

```bash
node -v
npm -v
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Line | Word / Symbol | What It Means |
| --- | --- | --- |
| `node -v` | `node` | Runs the Node.js program on your computer. |
| `node -v` | `-v` | Short for `--version`; tells Node to print its version number and exit. |
| `npm -v` | `npm` | Runs **Node Package Manager** (installed automatically with Node.js). |
| `npm -v` | `-v` | Prints npm's version number. |

</details>

**Expected output (example):**
```text
v26.x.x
11.x.x
```
*(Any Node.js `v20.19+`, `v22.12+`, `v24.x`, or `v26.x` works great for this entire course.)*

---

## Step 5: Install Git

### Windows
1. Download **Git for Windows** from [git-scm.com/download/win](https://git-scm.com/download/win).
2. Run the installer. Keeping the default settings is completely fine for beginners.
3. Click **Finish**. This also installs **Git Bash**, a clean terminal on Windows.

### macOS
Open Terminal and run:
```bash
git --version
```
If Git is not installed yet, macOS will pop up a window asking to install **Command Line Tools**—click **Install**. (Or run `brew install git` if using Homebrew.)

### Linux (Ubuntu / Debian)
```bash
sudo apt update && sudo apt install -y git
```

### Verify and Configure Git
Run these commands in your terminal, replacing the example name and email with your own:

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Part | What It Means |
| --- | --- |
| `git` | Calls the Git version control program. |
| `--version` | Prints the installed Git version (confirms Git is installed). |
| `config` | Opens/changes a Git setting. |
| `--global` | Applies this setting for your entire user account (all future projects). |
| `user.name "Your Name"` | Stores the author name attached to your code snapshots (commits). |
| `user.email "you@example.com"` | Stores the email attached to your commits (use the same email as GitHub). |

</details>

**Expected output for `git --version`:**
```text
git version 2.x.x
```

---

## Step 6: Terminal Basics (5 Commands You Actually Need)

Think of the terminal as File Explorer / Finder, controlled by typing short words.

| Command | Windows (PowerShell/CMD) | macOS / Linux | What It Does | Analogy |
| --- | --- | --- | --- | --- |
| Print current folder | `pwd` *(PowerShell)* or `cd` *(CMD)* | `pwd` | Shows the exact folder you are currently inside. | Looking at the street sign to see where you are. |
| List files inside | `ls` *(PowerShell)* or `dir` *(CMD)* | `ls` | Lists all files and subfolders in your current location. | Opening a drawer to see what is inside. |
| Change folder | `cd folder-name` | `cd folder-name` | Moves **into** `folder-name`. | Walking into a room. |
| Go back one folder | `cd ..` | `cd ..` | Moves **up** to the parent folder. | Walking back into the hallway. |
| Make new folder | `mkdir folder-name` | `mkdir folder-name` | Creates a brand-new empty folder. | Putting a new empty box on the desk. |

```mermaid
flowchart TD
    Home["Home Folder (~/Desktop)"] -->|"mkdir web-learning"| Created["Creates web-learning/"]
    Created -->|"cd web-learning"| Inside["Now inside web-learning/"]
    Inside -->|"cd .."| Home
```

---

## Step 7: Create Your Learning Folder & Final Check

Run these commands in your terminal to create one clean home for every exercise in this course:

```bash
cd Desktop
mkdir web-learning
cd web-learning
code .
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Command | Word / Symbol | What It Means |
| --- | --- | --- |
| `cd Desktop` | `cd` | "Change directory" (move into a folder). |
| `cd Desktop` | `Desktop` | The name of the folder you are entering. |
| `mkdir web-learning` | `mkdir` | "Make directory" (create a new folder). |
| `mkdir web-learning` | `web-learning` | The name of your new folder (no spaces, easier in terminals!). |
| `cd web-learning` | `cd web-learning` | Moves inside the folder you just created. |
| `code .` | `code` | Launches Visual Studio Code. |
| `code .` | `.` | A single dot means "the **current** folder right here." |

</details>

### Final Setup Checklist
- [ ] Chrome, Edge, or Firefox opens and DevTools (`F12` / `Cmd+Option+I`) works.
- [ ] VS Code opens cleanly with `code .` and has Live Server + Prettier installed.
- [ ] `node -v` prints a version (`20.19+`, `22.12+`, `24.x`, or `26.x`).
- [ ] `npm -v` prints a version number.
- [ ] `git --version` prints a version number.
- [ ] You have a `web-learning` folder open in VS Code.

---

## Quick Setup Troubleshooting

| Problem | Likely Cause | Quick Fix |
| --- | --- | --- |
| `'node' is not recognized` or `command not found: node` | Terminal opened before installing Node, or PATH not set. | Close and reopen VS Code/terminal. If it still fails, see [05-troubleshooting.md](./05-troubleshooting.md#node-or-npm-is-not-recognized). |
| PowerShell says `running scripts is disabled on this system` | Windows security policy blocks `npm` scripts by default. | Run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` in PowerShell, or see [05-troubleshooting.md](./05-troubleshooting.md#powershell-script-execution-blocked). |
| `'code' is not recognized` on macOS | VS Code shell command not installed. | Open VS Code → `Cmd+Shift+P` → **Shell Command: Install 'code' command in PATH**. |
| `mkdir` works but I am not inside the folder | `mkdir` only creates a folder; it does not move you into it. | Run `cd web-learning` after `mkdir web-learning`. |

---

**Ready for your first webpage?** Continue to [01-html.md — HTML Notes →](./01-html.md)
