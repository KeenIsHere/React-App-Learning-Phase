# 08 — Git & GitHub Team Workflow Guide (Zero to Team Pro)

When you code alone, saving files is easy. When you code in a **team**, 5 people editing the same project at once would overwrite each other's work in seconds. **Git** and **GitHub** solve that completely—they track every single change, let everyone work safely in parallel, and give teams a clean review process before code goes live.

**Navigation:** [← Course Home (README.md)](./README.md) | [00-setup.md](./00-setup.md) | [07-exercises.md](./07-exercises.md) | [Teacher's Guide](./teacherguide.md)

> [!TIP]
> Click any **🔍 Preview: Line-by-line & word-by-word explanation** button to break down commands before you run them!

---

## Table of Contents

1. [Git vs GitHub (What Is the Difference?)](#1-git-vs-github-what-is-the-difference)
2. [Basic Setup (One-Time Configuration + SSH Key)](#2-basic-setup-one-time-configuration--ssh-key)
3. [Core Git Cycle (Working Directory → Staging → Commit → Push)](#3-core-git-cycle-working-directory--staging--commit--push)
4. [Good `.gitignore` Rules (What NEVER to Commit)](#4-good-gitignore-rules-what-never-to-commit)
5. [Branches (Safe Parallel Work)](#5-branches-safe-parallel-work)
6. [Writing Great Commit Messages (Conventional Commits)](#6-writing-great-commit-messages-conventional-commits)
7. [Complete Team Workflow: Issues → Fork/Branch → PR → Review → Merge](#7-complete-team-workflow-issues--forkbranch--pr--review--merge)
   - [7.1 GitHub Issues (Task Tracking)](#71-github-issues-task-tracking)
   - [7.2 Forking vs Direct Branching](#72-forking-vs-direct-branching)
   - [7.3 Pull Requests (PRs) & Code Reviews](#73-pull-requests-prs--code-reviews)
   - [7.4 Syncing a Fork With Upstream](#74-syncing-a-fork-with-upstream)
8. [Handling Merge Conflicts Calmly](#8-handling-merge-conflicts-calmly)
9. [Advanced Git Skills for Teams](#9-advanced-git-skills-for-teams)
   - [9.1 `git stash` (Save Unfinished Work Temporarily)](#91-git-stash-save-unfinished-work-temporarily)
   - [9.2 Undoing Mistakes Safely (`restore`, `reset`, `revert`)](#92-undoing-mistakes-safely-restore-reset-revert)
   - [9.3 `git merge` vs `git rebase`](#93-git-merge-vs-git-rebase)
   - [9.4 `git cherry-pick`, Tags & Releases](#94-git-cherry-pick-tags--releases)
10. [Team Hygiene on GitHub (Branch Protection, Templates & Actions)](#10-team-hygiene-on-github-branch-protection-templates--actions)
11. [Troubleshooting Common Git & GitHub Errors](#11-troubleshooting-common-git--github-errors)
12. [Quick-Revision Cheat Sheet](#12-quick-revision-cheat-sheet)

---

## 1. Git vs GitHub (What Is the Difference?)

| Tool | Where It Lives | What It Does | Real-World Analogy |
| --- | --- | --- | --- |
| **Git** | **Your laptop** (local tool) | Saves version history ("snapshots") of your code folder and lets you create branches and undo mistakes. | **Microsoft Word's "Track Changes"** / a video game **Save Checkpoint** system. |
| **GitHub** | **The cloud / website** (`github.com`) | Hosts your Git repositories online so teams can share code, open **Issues**, review **Pull Requests**, and automate checks. | **Google Drive for code** + team review board. |

```mermaid
flowchart LR
    Laptop["Your Laptop (Git)"] <-->|"git push / git pull"| Cloud["GitHub (Shared Team Repo)"]
    Teammate["Teammate's Laptop (Git)"] <-->|"git push / git pull"| Cloud
```

---

## 2. Basic Setup (One-Time Configuration + SSH Key)

First make sure Git is installed (see [00-setup.md](./00-setup.md#step-5-install-git)). Then run:

```bash
git --version
git config --global user.name "Your Real Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global pull.rebase false
git config --list
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Command | Meaning |
| --- | --- |
| `git config --global user.name "..."` | Sets the author name stamped on every commit you make across all projects. |
| `git config --global user.email "..."` | Must match your GitHub account email so your green contribution squares & avatar appear. |
| `init.defaultBranch main` | Names the default branch `main` (modern team standard instead of `master`). |
| `pull.rebase false` | Uses standard merge when running `git pull` (safer and clearer for beginners). |
| `git config --list` | Prints all saved settings so you can verify there are no typos. |

</details>

### Connect Safely With SSH (No Password Prompts Every Push!)
1. Generate an SSH key pair:
   ```bash
   ssh-keygen -t ed25519 -C "you@example.com"
   ```
   *(Press Enter 3 times to accept defaults.)*
2. Copy your **public** key (the `.pub` file — **never** share the private file without `.pub`!):
   - **macOS:** `pbcopy < ~/.ssh/id_ed25519.pub`
   - **Windows (Git Bash):** `clip < ~/.ssh/id_ed25519.pub`
   - **Linux:** `cat ~/.ssh/id_ed25519.pub` (then copy the output)
3. Go to **GitHub → Settings → SSH and GPG keys → New SSH key**, paste it, and save.
4. Test the connection:
   ```bash
   ssh -T git@github.com
   ```
   **Expected output:** `Hi your-username! You've successfully authenticated...`

*(Alternative: install the official GitHub CLI `gh` and run `gh auth login`.)*

---

## 3. Core Git Cycle (Working Directory → Staging → Commit → Push)

Every single file in Git moves through **4 areas**:

```mermaid
flowchart LR
    WD["1. Working Directory (Edited files)"] -->|"git add"| ST["2. Staging Area (Ready to save)"]
    ST -->|"git commit -m '...'"| LR["3. Local Repo (Permanent snapshot)"]
    LR -->|"git push"| GH["4. GitHub Remote (Shared with team)"]
```

- **Real-world analogy:** Packing a box to mail to a friend.
  - Editing files = gathering items on the table (**Working Directory**).
  - `git add` = placing selected items **inside the box** (**Staging Area**).
  - `git commit` = **taping the box shut** and writing a label on it (**Local Repo**).
  - `git push` = **handing the box to the courier** (**GitHub**).

### Everyday Commands
```bash
git status                    # See what changed (run this constantly!)
git diff                      # Preview exact line-by-line edits not staged yet
git add index.html styles.css # Stage specific files (recommended)
git add .                     # Stage ALL changed files in this folder
git commit -m "feat: add navbar links"
git push origin main          # Upload commits to GitHub
git pull origin main          # Download latest teammate commits
git log --oneline -n 10       # View last 10 commits compactly
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Command | Word / Symbol | What It Means |
| --- | --- | --- |
| `git status` | `status` | Shows untracked, modified, and staged files in plain English (100% safe, changes nothing). |
| `git diff` | `diff` | Red `-` lines were removed; green `+` lines were added. |
| `git add .` | `.` | Means "all files in the current folder." Always run `git status` first so you don't accidentally add secret files! |
| `git commit -m "..."` | `-m` | Attaches a short commit message directly from the terminal. |
| `git push origin main` | `origin` | Default nickname for your GitHub repository URL. |
| `git push origin main` | `main` | The branch you are pushing. |
| `git log --oneline -n 10` | `--oneline -n 10` | One compact line per commit, showing the latest 10 commits. |

</details>

---

## 4. Good `.gitignore` Rules (What NEVER to Commit)

A **`.gitignore`** file at the root of your project tells Git which files/folders to ignore completely.

```text
# Dependencies (huge — teammates run npm install instead!)
node_modules/

# Build output (generated by npm run build)
dist/
build/

# Secrets & environment variables (NEVER push passwords or API keys!)
.env
.env.local

# OS & editor junk
.DS_Store
Thumbs.db
```

> [!CAUTION]
> **Never commit `.env`, API keys, passwords, or `node_modules/`.** If you accidentally commit a secret key to GitHub, **rotate/revoke that key immediately**—deleting it in a later commit does *not* erase it from Git history!

---

## 5. Branches (Safe Parallel Work)

A **branch** is a separate, safe timeline of your code. **`main` must ALWAYS stay clean and working!** Never code new features directly on `main`.

```mermaid
flowchart LR
    M1["main: C1"] --> M2["main: C2"]
    M2 --> F1["feat/login-form: C3"]
    F1 --> F2["feat/login-form: C4"]
    F2 -->|"Pull Request Merged"| M3["main: C5"]
    M2 --> M3
```

### Recommended Branch Naming Convention
| Prefix | When to Use | Example |
| --- | --- | --- |
| `feat/` | New feature | `feat/dark-mode-toggle` |
| `fix/` | Bug fix | `fix/cart-total-calculation` |
| `docs/` | Documentation only | `docs/update-readme-setup` |
| `refactor/` | Code cleanup (no behavior change) | `refactor/extract-navbar-component` |
| `chore/` | Tooling, packages, config | `chore/upgrade-vite` |

### Essential Branch Commands
```bash
git switch -c feat/login-form   # Create AND switch to a new branch
git branch                      # List local branches (* = current)
git switch main                 # Switch back to main
git branch -d feat/login-form   # Delete branch after it is merged
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Command | Meaning |
| --- | --- |
| `git switch -c feat/login-form` | Modern, clearer replacement for `git checkout -b`. `-c` means **create** the branch and move onto it. |
| `git branch -d feat/login-form` | Safely deletes a local branch **only if** it has already been merged (uppercase `-D` force-deletes). |

</details>

---

## 6. Writing Great Commit Messages (Conventional Commits)

A good commit message explains **what** changed and **why** so a teammate reading `git log` 6 months later understands instantly.

### Format
```text
<type>(<optional scope>): <short imperative summary>
```

### Examples: Bad vs Good
| ❌ Bad Commit Message | ✅ Good Commit Message |
| --- | --- |
| `update` | `feat(navbar): add mobile menu toggle button` |
| `fixed bug` | `fix(cart): prevent negative item quantity` |
| `stuff` | `docs(setup): add PowerShell execution policy fix` |
| `final final v2` | `refactor(hooks): extract useLocalStorage hook` |

**5 Quick Rules:**
1. Use lowercase prefix: `feat:`, `fix:`, `docs:`, `style:`, `refactor:`, `test:`, `chore:`.
2. Write in **imperative mood**: *"add login form"* (not *"added"* or *"adds"*).
3. Keep the first line under **72 characters**.
4. Make **small, focused commits** (one logical change per commit).
5. Reference an issue when relevant: `fix(auth): validate empty email (#14)`.

---

## 7. Complete Team Workflow: Issues → Fork/Branch → PR → Review → Merge

Here is the **exact day-to-day workflow** used by real engineering teams and open-source projects on GitHub:

```mermaid
flowchart TD
    I["1. Pick / Create GitHub Issue (#12)"] --> B["2. Fork (if external) or Clone repo"]
    B --> BR["3. Create feature branch (feat/12-login-ui)"]
    BR --> C["4. Code + small clear commits"]
    C --> P["5. git push origin feat/12-login-ui"]
    P --> PR["6. Open Pull Request ('Closes #12')"]
    PR --> R["7. Team Code Review + CI Checks"]
    R -->|Changes requested| C
    R -->|Approved!| M["8. Merge PR into main & delete branch"]
```

### 7.1 GitHub Issues (Task Tracking)
An **Issue** is a task card (bug report, feature request, or intern task).
- Give every issue a **clear title**, **steps to reproduce** (for bugs) or **acceptance criteria** (for features), **labels** (`bug`, `enhancement`, `good first issue`), and an **assignee**.
- **Magic keyword in PRs:** Writing **`Closes #12`** (or `Fixes #12`) inside your Pull Request description **automatically closes Issue #12** the moment your PR is merged!

### 7.2 Forking vs Direct Branching

| Model | When Teams Use It | How It Works |
| --- | --- | --- |
| **Shared Repo + Feature Branch** | Same company/intern team with write access | Everyone clones the main repo, creates feature branches, pushes, and opens PRs. |
| **Fork + Pull Request** | Open-source projects or interns without direct push access | You click **Fork** on GitHub (makes your own copy under your username), clone **your fork**, branch, push to your fork, and open a PR back to the **original (`upstream`)** repo. |

### 7.3 Pull Requests (PRs) & Code Reviews
A **Pull Request (PR)** asks the team: *"Please review my branch and merge it into `main`."*

#### Clean PR Description Template
```markdown
## What changed
- Added accessible Login form component with email & password validation.

## Why
Closes #12

## How to test
1. Run `npm run dev`
2. Open `/login`
3. Try submitting empty email -> should show validation error.

## Screenshots (for UI changes)
(Attach before/after image or GIF here)
```

#### Etiquette for Both Roles
- **As the PR author:** Keep PRs small (<300 lines if possible), test locally first, self-review the **Files changed** tab before asking for review, and respond kindly to feedback.
- **As the reviewer:** Comment on the **code, never the person**. Suggest concrete improvements (*"Consider checking `response.ok` here because `fetch` doesn't throw on 404"*). Use prefixes like **nit:** (tiny optional style tip) vs **blocker:** (must fix before merge).

### 7.4 Syncing a Fork With Upstream
When you work on a **fork**, keep it updated with the team's original repo:

```bash
# Run ONCE to link the original team repo as "upstream"
git remote add upstream git@github.com:TEAM-ORG/PROJECT-NAME.git
git remote -v

# Run regularly to get latest team changes into your fork
git switch main
git fetch upstream
git merge upstream/main
git push origin main
```

<details>
<summary>🔍 Preview: Line-by-line & word-by-word explanation</summary>

| Command | Meaning |
| --- | --- |
| `origin` | Points to **your fork** on GitHub. |
| `upstream` | Points to the **original team repository**. |
| `git fetch upstream` | Downloads latest info from the original repo without touching your files yet. |
| `git merge upstream/main` | Combines the team's latest `main` commits into your local `main`. |
| `git push origin main` | Updates **your fork** on GitHub so it matches the team repo. |

</details>

---

## 8. Handling Merge Conflicts Calmly

A **merge conflict** happens when **you and a teammate edited the exact same line** of the same file. It is completely normal—nothing is broken!

When it happens, Git inserts markers inside the file:

```text
<<<<<<< HEAD
<h1>Welcome to DevNotes</h1>
=======
<h1>Welcome to Our Team App</h1>
>>>>>>> feat/update-title
```

### Step-by-Step Fix
1. Open the conflicted file in **VS Code** (it highlights conflicts with helpful clickable buttons: *Accept Current Change*, *Accept Incoming Change*, *Accept Both Changes*).
2. Choose or combine the right code **and delete all three marker lines** (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Save the file and test that the app still runs!
4. Finish the merge:
   ```bash
   git add conflicted-file.jsx
   git commit -m "chore: resolve merge conflict in header title"
   ```

*(Want to cancel the merge completely and start over? Run `git merge --abort`!)*

---

## 9. Advanced Git Skills for Teams

### 9.1 `git stash` (Save Unfinished Work Temporarily)
Need to switch branches right now to fix an urgent bug, but your current code is half-finished?

```bash
git stash push -m "half-done cart UI"  # Shelve uncommitted changes
git switch main                        # Switch cleanly!
# ...do your quick fix...
git switch feat/cart
git stash pop                          # Bring your shelved work back
```

### 9.2 Undoing Mistakes Safely (`restore`, `reset`, `revert`)

| Situation | Safe Command | Danger Level |
| --- | --- | --- |
| Undo unsaved edits in **one file** before staging | `git restore file.js` | Safe for that file's edits (discards local changes). |
| Unstage a file you ran `git add` on | `git restore --staged file.js` | **100% safe** (keeps your code!). |
| Undo your **last local commit** (not pushed yet), keeping edits | `git reset --soft HEAD~1` | Safe **only before pushing**. |
| Undo a commit **already pushed to GitHub** (shared branch!) | `git revert <commit-hash>` | **Team-safe!** Creates a new commit that reverses the old one without rewriting shared history. |

> [!WARNING]
> Never run `git push --force` on a shared branch like `main`! If you ever rewrite history on your **own** feature branch after a rebase, use `git push --force-with-lease` (much safer).

### 9.3 `git merge` vs `git rebase`
Both bring latest `main` changes into your feature branch:
- **`git merge main`:** Creates a merge commit. Preserves exact history. **Best default for beginners.**
- **`git rebase main`:** Replays your feature commits on top of the latest `main` for a clean straight history. *(Rule: only rebase your **own** unshared feature branch—never rebase `main`!)*

### 9.4 `git cherry-pick`, Tags & Releases
```bash
# Copy ONE specific commit from another branch onto your current branch
git cherry-pick <commit-hash>

# Mark a version release (e.g., v1.0.0)
git tag -a v1.0.0 -m "First intern team release"
git push origin v1.0.0
```

---

## 10. Team Hygiene on GitHub (Branch Protection, Templates & Actions)

Once your team repo is set up, configure these **4 pro settings**:

1. **Branch Protection Rules** (*Repo → Settings → Rules / Branches*):
   - Require a **Pull Request** before merging to `main` (nobody accidentally pushes broken code straight to `main`!).
   - Require at least **1 teammate approval**.
   - Require status checks (like `npm run build`) to pass.
2. **PR & Issue Templates:** Add `.github/pull_request_template.md` and `.github/ISSUE_TEMPLATE/` so every issue and PR stays clean and consistent.
3. **CODEOWNERS file:** Add `.github/CODEOWNERS` to auto-request review from the right team lead for specific folders.
4. **Basic GitHub Actions CI** (`.github/workflows/ci.yml`) — auto-runs `npm ci` and `npm run build` on every Pull Request:

```yaml
name: CI Build Check
on:
  pull_request:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
      - run: npm ci
      - run: npm run build
```

*(Note: verify latest action major versions in GitHub Marketplace if your repo requires newer Node/Action versions — **needs verification** for future LTS bumps.)*

---

## 11. Troubleshooting Common Git & GitHub Errors

| Exact Error / Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `Permission denied (publickey)` | SSH key not added to GitHub or wrong account. | Run `ssh -T git@github.com` and verify your `.pub` key is in GitHub → Settings → SSH keys. |
| `! [rejected] ... (fetch first)` / `non-fast-forward` | Remote branch has newer commits you don't have locally. | Run `git pull origin <branch>`, resolve any conflict, then `git push`. |
| `fatal: not a git repository` | You are in the wrong folder (no `.git/` folder here). | Run `cd` into your actual project folder (or `git init` for a brand-new repo). |
| `You are in 'detached HEAD' state` | You checked out a single commit hash instead of a branch. | Run `git switch main` (or `git switch -c backup` to save work made there). |
| Accidentally committed on `main` (not pushed yet!) | Forgot to create a branch first. | Run `git switch -c feat/my-work` (moves you to a new branch with your commit). |
| Accidentally pushed `node_modules/` | Missing `.gitignore`. | Add `node_modules/` to `.gitignore`, then run `git rm -r --cached node_modules && git commit -m "chore: untrack node_modules"`. |

---

## 12. Quick-Revision Cheat Sheet

```bash
# Setup (once)
git config --global user.name "Name"
git config --global user.email "you@example.com"

# Start work
git clone <url>
git switch main && git pull origin main
git switch -c feat/short-name

# Save & share work
git status
git diff
git add <files>
git commit -m "feat(scope): clear message"
git push -u origin feat/short-name

# Review & sync
git fetch upstream && git merge upstream/main
git stash push -m "wip" / git stash pop
git revert <commit-hash>
git branch -d feat/short-name
```

---

**Want more practice?** Head back to [07-exercises.md](./07-exercises.md) or [Course Home (README.md)](./README.md).
