# Git Merging Complete Guide

# What is Merging?

Merging means:

> combining changes from one branch into another branch

Usually:

```txt
feature branch → main branch
```

---

# Why Merging Exists

Suppose you created a feature branch:

```txt
main
A --- B

feature-auth
      \
       C --- D
```

Commits `C` and `D` exist only inside `feature-auth`.

To bring those changes into `main`, we merge.

---

# Basic Merge Workflow

## Step 1: Create branch

```bash
git switch -c feature-auth
```

---

## Step 2: Add commits

```bash
git add .
git commit -m "Added login API"

git add .
git commit -m "Added JWT auth"
```

History becomes:

```txt
main
A --- B

feature-auth
      \
       C --- D
```

---

## Step 3: Switch to main

```bash
git switch main
```

---

## Step 4: Merge branch

```bash
git merge feature-auth
```

Result:

```txt
main
A --- B --- C --- D
```

Now auth feature becomes part of `main`.

---

# What Does Merge Actually Do?

Merge takes commits from one branch and integrates them into another branch.

---

# Important Mental Model

A branch is:

```txt
a pointer to commits
```

Merging means:

```txt
combine histories of two branches
```

---

# Types of Merge

# 1. Fast-Forward Merge

Happens when target branch has not changed.

Before merge:

```txt
main
A --- B

feature
      \
       C --- D
```

After merge:

```txt
A --- B --- C --- D
                  ↑
                main
```

Git simply moves branch pointer forward.

No merge commit created.

---

# 2. Three-Way Merge

Happens when both branches changed independently.

Example:

```txt
main
A --- B --- E

feature
      \
       C --- D
```

Now Git creates merge commit:

```txt
        C --- D
       /       \
A --- B --- E --- M
```

`M` = merge commit

---

# What is a Merge Commit?

A merge commit:

- combines histories
- has two parent commits
- represents merged project state

---

# Merge Conflicts

Most important topic in merging.

Conflicts happen when same lines are changed differently.

---

# Example

## Main branch

```js
const port = 3000;
```

## Feature branch

```js
const port = 5000;
```

Git cannot decide which version to keep.

---

# Conflict Markers

Git shows:

```js
<<<<<<< HEAD
const port = 3000;
=======
const port = 5000;
>>>>>>> feature-auth
```

Meaning:

- `HEAD` = current branch
- below `=======` = incoming branch changes

---

# Resolving Conflict

Manually edit file:

```js
const port = process.env.PORT || 5000;
```

Then:

```bash
git add .
git commit
```

Conflict resolved.

---

# Important Merge Commands

## Merge branch

```bash
git merge feature-auth
```

---

## Abort merge

```bash
git merge --abort
```

---

## Delete merged branch

```bash
git branch -d feature-auth
```

---

# Real Workflow Example

## Create branch

```bash
git switch main
git pull

git switch -c feature-chat
```

---

## Work and commit

```bash
git add .
git commit -m "Added socket connection"
```

---

## Merge into main

```bash
git switch main
git merge feature-chat
```

---

## Delete branch

```bash
git branch -d feature-chat
```

---

# Visual Understanding

## Before merge

```txt
A --- B  (main)
       \
        C --- D  (feature)
```

---

## After fast-forward merge

```txt
A --- B --- C --- D
```

---

## After three-way merge

```txt
        C --- D
       /       \
A --- B --- E --- M
```

---

# Merging Main Into Feature Branch

Suppose teammates updated main.

You should sync feature branch:

```bash
git switch feature-auth
git merge main
```

This reduces future conflicts.

---

# Why Long-Lived Branches Are Dangerous

Suppose:

- main changes heavily
- feature branch changes heavily

After weeks, merge conflicts become huge.

So professional teams:

- keep branches short-lived
- merge frequently
- sync with main regularly

---

# Merge vs Rebase (Preview)

## Merge preserves history

```txt
A --- B --- M
       \   /
        C-D
```

---

## Rebase rewrites history

```txt
A --- B --- C --- D
```

Rebase will be learned later.

---

# Important Things Merging Does NOT Do

Merging does NOT:

- delete history
- overwrite whole project
- remove commits

It only:

- combines histories
- combines file changes

---

# Best Practices

## 1. Pull latest changes before merging

```bash
git switch main
git pull
```

---

## 2. Keep feature branches small

Smaller branches are easier to merge.

---

## 3. Merge frequently

Avoid huge conflicts.

---

## 4. Resolve conflicts carefully

Never blindly delete conflict markers.

Understand both changes.

---

# Useful Commands Summary

## Merge branch

```bash
git merge feature-auth
```

## Abort merge

```bash
git merge --abort
```

## Delete merged branch

```bash
git branch -d feature-auth
```

---

# Final Mental Model

A branch is:

```txt
a timeline of commits
```

Merging means:

```txt
take commits from one timeline
and integrate them into another
```