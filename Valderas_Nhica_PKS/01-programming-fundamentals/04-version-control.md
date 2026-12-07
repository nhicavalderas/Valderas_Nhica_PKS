# 04 · Version Control

> **Valderas_Nhica_PKS / 01-programming-fundamentals**  
> Git fundamentals, branching strategies, workflow best practices, and GitHub collaboration.

---

## Table of Contents

1. [Git Fundamentals](#1-git-fundamentals)
2. [Branching Strategies](#2-branching-strategies)
3. [Merge vs Rebase](#3-merge-vs-rebase)
4. [Pull Requests & Code Review](#4-pull-requests--code-review)
5. [.gitignore Patterns](#5-gitignore-patterns)
6. [Conventional Commits](#6-conventional-commits)
7. [GitHub Remote Repositories](#7-github-remote-repositories)
8. [External References](#external-references)

---

## 1. Git Fundamentals

### 1.1 Core Concepts

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Git Data Flow                                     │
│                                                                     │
│  Working        Staging          Local            Remote            │
│  Directory      Area (Index)     Repository       Repository        │
│  ─────────      ────────────     ──────────        ──────────       │
│                                                                     │
│  [edit files]──git add──►[stage]──git commit──►[.git/]             │
│       ◄──────────────git restore──────────────────────             │
│       ◄──────git restore --staged──[unstage]                       │
│                                        │                            │
│                                   git push ──────────────────────► │
│                                        ◄── git pull / git fetch ── │
│                                        ◄── git clone ──────────── │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.2 Essential Commands

```bash
# ─── SETUP ──────────────────────────────────────────────────────────
git config --global user.name  "Your Name"
git config --global user.email "you@example.com"
git config --global core.editor "code --wait"   # VS Code as editor
git config --list                               # show all config

# ─── INITIALISE ─────────────────────────────────────────────────────
git init                        # new repo in current directory
git init my-project             # new repo in my-project/
git clone https://github.com/user/repo.git
git clone https://…repo.git my-local-name   # custom directory name

# ─── STAGING & COMMITTING ───────────────────────────────────────────
git status                      # show working tree status
git add filename.txt            # stage a specific file
git add .                       # stage all changes
git add -p                      # interactively stage hunks
git commit -m "feat: add login form"
git commit --amend -m "fix: corrected commit message"  # rewrite last commit

# ─── INSPECTING HISTORY ─────────────────────────────────────────────
git log --oneline --graph --all # compact history with branch graph
git log -n 10                   # last 10 commits
git show <commit-hash>          # show commit details + diff
git diff                        # unstaged changes
git diff --staged               # staged vs last commit
git diff main..feature-branch   # compare branches

# ─── UNDOING CHANGES ────────────────────────────────────────────────
git restore filename.txt         # discard working dir changes
git restore --staged filename.txt # unstage (keep working dir changes)
git reset HEAD~1                 # undo last commit, keep staged
git reset --hard HEAD~1          # ⚠️  undo last commit, lose changes
git revert <commit-hash>         # create undo commit (safe for shared branches)

# ─── REMOTES ────────────────────────────────────────────────────────
git remote -v                    # list remotes
git remote add origin https://github.com/user/repo.git
git push origin main             # push to remote
git push -u origin main          # push + set upstream (first time)
git pull                         # fetch + merge
git fetch origin                 # fetch without merging
git pull --rebase origin main    # fetch + rebase (cleaner history)
```

### 1.3 Git Objects Model

```
┌──────────────────────────────────────────────────────┐
│  Git Object Types                                    │
│                                                      │
│  blob   — file content (any version)                 │
│  tree   — directory listing (names + blob refs)      │
│  commit — snapshot pointer + metadata + parent ref   │
│  tag    — annotated tag pointing to a commit         │
│                                                      │
│  commit ──► tree ──► tree ──► blob (file content)   │
│    │                  └──► blob                      │
│    └──► parent commit                                │
└──────────────────────────────────────────────────────┘
```

### 1.4 Command Quick Reference

| Command              | Description                                    |
|----------------------|------------------------------------------------|
| `git init`           | Initialise new local repository                |
| `git clone <url>`    | Copy remote repo locally                       |
| `git status`         | Show staged, unstaged, untracked files         |
| `git add <file>`     | Stage changes for next commit                  |
| `git commit -m`      | Record staged snapshot                         |
| `git push`           | Upload local commits to remote                 |
| `git pull`           | Fetch and integrate remote changes             |
| `git fetch`          | Download remote changes (don't merge yet)      |
| `git log`            | Show commit history                            |
| `git diff`           | Show changes not yet staged                    |
| `git stash`          | Temporarily shelve uncommitted changes         |
| `git stash pop`      | Re-apply most recent stash                     |
| `git tag v1.0.0`     | Tag current commit (e.g. release)              |

---

## 2. Branching Strategies

### 2.1 Branch Basics

```bash
git branch                       # list local branches
git branch -a                    # list all (local + remote)
git branch feature/login         # create branch
git switch feature/login         # switch to branch (modern)
git checkout feature/login       # switch (classic)
git switch -c feature/login      # create AND switch
git branch -d feature/login      # delete (safe — merged only)
git branch -D feature/login      # force delete
git push origin --delete feature/login  # delete remote branch
```

### 2.2 Feature Branch Workflow

The simplest effective workflow for small to medium teams.

```
main ──●──────────────────────────────────────●── release
       │                                      │
       └── feature/user-auth ──●──●──●──merge─┘
       │
       └── feature/payment ──●──●──merge──►
       │
       └── fix/navbar-crash ──●──merge──►
```

**Rules:**
- `main` is always deployable
- All work happens on short-lived feature branches
- Merge via Pull Request with review
- Delete branch after merge

### 2.3 Git Flow

A more structured model with dedicated long-lived branches.

```
main      ──●─────────────────────────────────────────●── (releases)
            │                                         │
            └── develop ──●──●──●──●──●──●──●──release/1.2──●──
                         │       │         │
             feature/A ──●──●──merge       │
                                    feature/B ──●──●──merge
                         │
                  hotfix/critical ──●──merge──► main + develop
```

| Branch        | Purpose                                        | Merges into             |
|---------------|------------------------------------------------|-------------------------|
| `main`        | Production-ready code only                     | —                       |
| `develop`     | Integration branch for features                | `main` (via release)    |
| `feature/*`   | New functionality                              | `develop`               |
| `release/*`   | Release preparation, bugfixes                  | `main` + `develop`      |
| `hotfix/*`    | Emergency production fixes                     | `main` + `develop`      |

**Best for:** Projects with scheduled releases and multiple parallel feature streams.

### 2.4 Trunk-Based Development

Simple, high-velocity model preferred by many engineering teams.

```
main/trunk ──●──●──●──●──●──●──●──●──►  (always deployable, CI runs on every commit)
             │  │     │
           short-lived feature branches (< 1-2 days)
           merged directly to main after review
```

**Rules:**
- One primary branch (`main` or `trunk`)
- Feature branches are extremely short-lived (hours to 2 days max)
- Feature flags hide incomplete features from users
- Continuous integration (CI) must pass before every merge

**Best for:** Experienced teams with strong CI/CD, continuous deployment.

### 2.5 Strategy Comparison

| Factor                | Feature Branch   | Git Flow         | Trunk-Based      |
|-----------------------|------------------|------------------|------------------|
| Complexity            | Low              | High             | Low              |
| Release cadence       | On demand        | Scheduled        | Continuous       |
| Parallel feature work | Good             | Excellent        | Requires flags   |
| Merge conflicts       | Moderate         | Higher           | Minimal          |
| Best team size        | Any              | 5+ / multi-team  | Any (CI mature)  |
| Rollback              | Via revert       | Hotfix branch    | Feature flags    |

---

## 3. Merge vs Rebase

### 3.1 Merge

Creates a **merge commit** that joins two branch histories together. Non-destructive — all history preserved.

```bash
git switch main
git merge feature/login
# or with message
git merge --no-ff feature/login -m "Merge feature/login into main"
```

```
Before:                         After merge:
main  ──A──B──C                 main  ──A──B──C──M  (M = merge commit)
               \                                / \
feature ──D──E──F               feature ──D──E──F  │
```

**When to use merge:**
- Merging feature branches into shared/protected branches
- When preserving exact history is important
- In Git Flow on `develop` and `main`

### 3.2 Rebase

**Replays** commits from one branch on top of another. Rewrites history — creates clean linear log.

```bash
git switch feature/login
git rebase main              # replay feature commits on top of main

# Interactive rebase — squash, reorder, edit commits
git rebase -i HEAD~3         # last 3 commits
```

```
Before:                        After rebase:
main  ──A──B──C                main  ──A──B──C
               \                              \
feature ──D──E──F              feature         D'──E'──F'
```

**When to use rebase:**
- Cleaning up a feature branch before opening a PR
- Staying up-to-date with main on a local branch
- **Never** rebase shared/public branches (rewrites shared history)

### 3.3 Merge vs Rebase Comparison

| Aspect               | Merge (`git merge`)              | Rebase (`git rebase`)             |
|----------------------|----------------------------------|-----------------------------------|
| History              | Non-linear (preserves branches)  | Linear (cleaner)                  |
| Original commits     | Preserved                        | Rewritten (new hashes)            |
| Merge commit         | ✅ Created                       | ❌ None                           |
| Conflicts            | Resolved once                    | Resolved per replayed commit      |
| Safety on shared     | ✅ Safe always                   | ⚠️  Never rebase public branches  |
| Audit trail          | Full context preserved           | History looks clean/linear        |
| `git log` readability| Harder (branchy)                 | Easier (linear)                   |

### 3.4 The Golden Rule of Rebase

> **Never rebase commits that have been pushed to a shared remote branch.**  
> Rebasing rewrites commit hashes. If others have based work on those commits, their histories will diverge and create major conflicts.

```bash
# ✅ Safe — rebasing your local feature branch before pushing
git switch feature/my-work
git fetch origin
git rebase origin/main    # bring in latest main, replay your commits on top

# ✅ Then push for the first time
git push origin feature/my-work

# ⚠️  DANGEROUS — if others have already pulled your branch
git rebase origin/main
git push --force origin feature/my-work  # rewrites remote history
```

---

## 4. Pull Requests & Code Review

### 4.1 PR Workflow

```
Developer                     Reviewer(s)               CI/CD
─────────                     ──────────                ─────
1. Create feature branch
2. Make commits
3. Push to remote
4. Open Pull Request ──────────────────────────────► Run checks
   (description,                                    (lint, tests,
   screenshots,                                      build)
   linked issues)
                      5. Review code ◄────────── ✅ or ❌
                         - Comments
                         - Suggestions
                         - Approvals
6. Address feedback
   (push more commits)
                      7. Approve PR
8. Merge PR ──────────────────────────────────────► Deploy
9. Delete branch
```

### 4.2 Writing Good PR Descriptions

```markdown
## Summary
Brief description of what this PR does and why.

## Changes
- Added `UserAuthService` with JWT token handling
- Updated login form to use the new service
- Added unit tests for token expiry edge cases

## Screenshots (if UI changes)
[before/after screenshots]

## Testing
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Manually tested on Chrome, Firefox, Safari

## Linked Issues
Closes #123
Related to #456
```

### 4.3 Code Review Best Practices

**For Reviewers:**
- Review the _purpose_ of the change, not just the code
- Leave specific, actionable comments
- Distinguish blockers (`must fix`) from suggestions (`nit:`)
- Approve when your concerns are addressed — don't block on personal preferences

**For Authors:**
- Keep PRs small and focused (< 400 lines ideally)
- Write a clear description — context saves reviewer time
- Respond to every comment (even if just "Done" or "Acknowledged")
- Don't take review comments personally

```
# Review comment conventions
# MUST:  blocking, needs resolution before merge
# SHOULD: strong suggestion
# NIT:   minor style/preference (non-blocking)
# Q:     question for understanding
# IDEA:  future consideration

# Example comment:
# NIT: Prefer `const` over `let` here since `count` isn't reassigned.
```

---

## 5. .gitignore Patterns

### 5.1 Pattern Syntax

```gitignore
# Comment — entire line ignored

# ─── EXACT MATCHES ────────────────────────────────────────────────
secret.txt            # ignore file named secret.txt anywhere
/config.env           # ignore ONLY at repo root (leading slash)

# ─── WILDCARDS ────────────────────────────────────────────────────
*.log                 # ignore all .log files
*.min.js              # ignore all minified JS
**/*.map              # ignore .map files anywhere (double star = any depth)
temp*                 # ignore files starting with "temp"

# ─── DIRECTORIES ──────────────────────────────────────────────────
node_modules/         # trailing slash = directory only
dist/
.venv/
__pycache__/
.dart_tool/

# ─── NEGATION ─────────────────────────────────────────────────────
*.env
!.env.example         # exception — track the example file

# ─── SPECIFIC PATHS ───────────────────────────────────────────────
src/generated/        # ignore generated files in src/
docs/*.pdf            # ignore PDFs only in docs/
```

### 5.2 Common .gitignore Templates

**JavaScript / Node.js:**
```gitignore
node_modules/
dist/
build/
.env
.env.local
.env.*.local
*.log
npm-debug.log*
yarn-error.log*
.DS_Store
.vscode/settings.json
coverage/
.nyc_output/
```

**Python:**
```gitignore
__pycache__/
*.py[cod]
*$py.class
*.egg-info/
.venv/
venv/
env/
.env
dist/
build/
*.so
.mypy_cache/
.pytest_cache/
.coverage
htmlcov/
```

**Flutter / Dart:**
```gitignore
.dart_tool/
.packages
build/
*.g.dart           # generated files — sometimes tracked
pubspec.lock       # for apps: commit; for packages: ignore
.flutter-plugins
.flutter-plugins-dependencies
ios/Pods/
android/.gradle/
*.class
*.iml
```

### 5.3 Useful .gitignore Commands

```bash
# Check if a file is ignored
git check-ignore -v path/to/file

# Clear tracking for files now in .gitignore
git rm -r --cached .
git add .
git commit -m "chore: update gitignore and remove cached files"

# Globally ignore files for all repos (e.g., OS junk)
git config --global core.excludesFile ~/.gitignore_global
echo ".DS_Store" >> ~/.gitignore_global
echo "Thumbs.db" >> ~/.gitignore_global
```

---

## 6. Conventional Commits

Conventional Commits is a specification for commit messages that enables **automated changelogs**, **semantic versioning**, and clearer history.

### 6.1 Format

```
<type>[optional scope]: <short description>

[optional body — wrap at 72 chars]

[optional footer(s)]
```

### 6.2 Types

| Type       | Purpose                                             | Version Bump |
|------------|-----------------------------------------------------|--------------|
| `feat`     | New feature                                         | MINOR        |
| `fix`      | Bug fix                                             | PATCH        |
| `docs`     | Documentation only                                  | None         |
| `style`    | Formatting, whitespace (no code change)             | None         |
| `refactor` | Code change that neither fixes nor adds feature     | None         |
| `perf`     | Performance improvement                             | PATCH        |
| `test`     | Adding or correcting tests                          | None         |
| `build`    | Build system or dependency changes                  | None         |
| `ci`       | CI configuration changes                            | None         |
| `chore`    | Maintenance, tooling, no production code change     | None         |
| `revert`   | Reverts a previous commit                           | —            |

**BREAKING CHANGE:** append `!` or add footer `BREAKING CHANGE:` → triggers MAJOR bump.

### 6.3 Examples

```bash
# Feature
git commit -m "feat(auth): add OAuth2 login with Google"

# Bug fix with scope
git commit -m "fix(cart): correct total calculation on discount apply"

# Docs
git commit -m "docs: add contributing guide to README"

# Breaking change
git commit -m "feat(api)!: rename endpoint /users to /accounts

BREAKING CHANGE: All clients must update their API calls from /users to /accounts."

# Chore
git commit -m "chore(deps): update flutter SDK to 3.19.0"

# Revert
git commit -m "revert: feat(auth): add OAuth2 login with Google

Reverts commit abc1234 — caused session persistence issues."

# With body
git commit -m "fix(parser): handle empty CSV rows gracefully

Previously, empty rows caused an uncaught IndexError. Now they are
skipped with a warning log. Adds test coverage for this case.

Closes #201"
```

### 6.4 Commit Message Rules

```
✅ DO
  • Use imperative mood: "add feature" not "added feature"
  • Keep subject line under 72 characters
  • Separate subject from body with blank line
  • Reference issue numbers in footer: "Closes #42"

❌ DON'T
  • Use vague messages: "fix bug", "update code", "WIP"
  • Commit unrelated changes together
  • Include debugging code or commented-out blocks
```

---

## 7. GitHub Remote Repositories

### 7.1 Remote Setup

```bash
# Add a remote
git remote add origin https://github.com/username/repo.git
git remote add upstream https://github.com/original/repo.git  # for forks

# Rename / remove remote
git remote rename origin github
git remote remove old-remote

# Inspect
git remote -v
git remote show origin
```

### 7.2 GitHub Workflow — Fork & Contribute

```
Original Repo (upstream)
      │
      ├── Fork ──► Your GitHub Fork (origin)
                        │
                        ├── Clone locally
                        │
                        ├── Create branch: git switch -c fix/issue-99
                        │
                        ├── Make changes + commit
                        │
                        ├── Sync with upstream:
                        │       git fetch upstream
                        │       git rebase upstream/main
                        │
                        ├── Push: git push origin fix/issue-99
                        │
                        └── Open Pull Request: fork → upstream
```

### 7.3 Tags & Releases

```bash
# Lightweight tag
git tag v1.0.0
git push origin v1.0.0

# Annotated tag (recommended for releases)
git tag -a v1.0.0 -m "Release v1.0.0 — initial stable release"
git push origin v1.0.0

# Push all tags
git push origin --tags

# List tags
git tag -l "v1.*"

# Delete tag
git tag -d v1.0.0-beta
git push origin --delete v1.0.0-beta
```

### 7.4 Useful GitHub Actions Snippet

```yaml
# .github/workflows/ci.yml — run tests on every push and PR
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

      - name: Run lint
        run: npm run lint
```

### 7.5 Git Cheat Sheet Summary

```
┌─────────────────────────────────────────────────────────────────┐
│  DAILY WORKFLOW                                                  │
│                                                                  │
│  git switch -c feature/my-task      # new branch                │
│  [... make changes ...]                                         │
│  git add -p                          # stage selectively        │
│  git commit -m "feat: ..."           # conventional commit      │
│  git push -u origin feature/my-task  # push + set upstream      │
│  [open PR on GitHub]                                            │
│  [address review comments]                                      │
│  [merge via GitHub UI]                                          │
│  git switch main && git pull         # sync local main          │
│  git branch -d feature/my-task       # clean up local branch    │
│                                                                  │
│  SYNC WITH REMOTE MAIN (keep branch up to date)                 │
│  git fetch origin                                               │
│  git rebase origin/main              # rebase your branch       │
│                                                                  │
│  OOPS COMMANDS                                                  │
│  git restore .                        # discard all changes     │
│  git reset HEAD~1                     # undo last commit        │
│  git revert <hash>                    # safe undo (shared)      │
│  git stash && git stash pop           # save/restore work       │
└─────────────────────────────────────────────────────────────────┘
```

---

## External References

- [Pro Git Book (free) — git-scm.com](https://git-scm.com/book/en/v2)
- [Conventional Commits Specification](https://www.conventionalcommits.org/en/v1.0.0/)
- [GitHub Docs — Pull Requests](https://docs.github.com/en/pull-requests)

---

← [Back to README](../README.md) · [← 03 — Scripting Languages](./03-scripting-languages.md)
