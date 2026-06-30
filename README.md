# Git & GitHub — Field Notes

A working reference for managing identities, branches, and shipping code to GitHub from the command line.

## Contents

- [Email identity](#email-identity)
- [Branches](#branches)
- [Uploading a project for the first time](#uploading-a-project-for-the-first-time)
- [Updating an existing repository](#updating-an-existing-repository)

---

## Email identity

Check which email Git is signing commits with, then change it per-repo or globally.

**Check the current email**
```bash
git config user.email
git config --global user.email
```

**Set a new email**
```bash
git config user.email "your-new-email@example.com"
git config --global user.email "your-new-email@example.com"
```

---

## Branches

Create and switch to a new feature branch:
```bash
git checkout -b feature
```

---

## Uploading a project for the first time

### Option A — create the repo manually, then push

```bash
gh auth login
git init
git add .
git commit -m "first commit"
git config user.email "your-new-email@example.com"
git branch          # check the current branch
gh repo new
```

### Option B — one command creates the repo and links the remote

```bash
gh auth login
git init
git add .
git commit -m "first commit"
git branch          # optional check
gh repo create <repository-name> --public --source=. --remote=origin
# shorthand:
gh repo create my-awesome-project -p -s . -r origin
```

If you'd rather link the remote manually instead of using `gh repo create`:
```bash
git remote add origin https://github.com/your-username/repo-name.git
```

Then push:
```bash
git push -u origin main
```

---

## Updating an existing repository

### Step 1 — connect to the repo

```bash
gh auth login
```

For a **new** repository:
```bash
git init
git add .
```

To link to an **existing** repository instead:
```bash
git remote add origin https://github.com/yourusername/your-repo.git
```

### Step 2 — commit and push

Pick the path that matches your intent.

> ⚠️ **Force push — overwrites remote history.** Use only when you intend to discard anything on the remote that isn't in your local branch.
> ```bash
> git add .
> git commit -m "Merge conflict resolved"
> git push --force origin main
> ```

> ✅ **Safe update — keeps history intact.** Pulls and rebases first so nothing is lost.
> ```bash
> git pull origin main --rebase
> git push -u origin main
> git add .
> git commit -m "Merge conflict resolved"
> git push -u origin main
> ```

---

### Quick reference

| Action | Command |
|---|---|
| Check email | `git config user.email` |
| Set email | `git config user.email "you@example.com"` |
| New branch | `git checkout -b feature` |
| Init repo | `git init` |
| Stage all | `git add .` |
| Commit | `git commit -m "message"` |
| Create GitHub repo | `gh repo create <name> -p -s . -r origin` |
| Push (first time) | `git push -u origin main` |
| Safe pull before push | `git pull origin main --rebase` |
| Force push (destructive) | `git push --force origin main` |
