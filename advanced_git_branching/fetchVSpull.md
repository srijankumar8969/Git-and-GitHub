# Git Fetch vs Git Pull

# What is `git fetch`?

`git fetch` downloads latest updates from the remote repository WITHOUT changing your current working code.

It updates:

- remote tracking branches
- commit history information

But it does NOT:

- merge changes
- modify your files
- change your current branch

---

# Example

Before fetch:

```txt
Local main:
A --- B

Remote main:
A --- B --- C
```

Run:

```bash
git fetch origin
```

After fetch:

```txt
main
A --- B

origin/main
A --- B --- C
```

Your local branch remains unchanged.

---

# What is `git pull`?

`git pull` downloads updates AND immediately integrates them into your current branch.

Internally:

```txt
git pull
= git fetch + git merge
```

So pull can directly change your files.

---

# Example

Before pull:

```txt
Local main:
A --- B

Remote main:
A --- B --- C
```

Run:

```bash
git pull
```

After pull:

```txt
main
A --- B --- C
```

Your branch gets updated immediately.

---

# Key Difference

## `git fetch`

```txt
Download updates only
```

Safe and non-destructive.

---

## `git pull`

```txt
Download + merge updates
```

Changes your current branch immediately.

---

# Professional Workflow

Many developers prefer:

```bash
git fetch origin
git rebase origin/main
```

instead of directly using:

```bash
git pull
```

because it gives more control and cleaner history.

---

# Useful Commands

## Fetch updates

```bash
git fetch origin
```

---

## Pull updates

```bash
git pull
```

---

## View all branches

```bash
git branch -a
```

---

## Compare local vs remote

```bash
git log main..origin/main --oneline
```

---

# Final Mental Model

## Fetch

```txt
"Bring me latest information from GitHub,
but don't change my code yet."
```

---

## Pull

```txt
"Bring latest changes and apply them immediately."
```