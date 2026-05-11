commits are like the checkpoint in your project history
branch is a timeline of the commits and the head points to the current branch

//when we clone a repo form the github then all the repos get into our remote repo but if we get to see only the default branch when we do git branch in our local repo
//but we can switch to other banches by just the same switch command : (●'◡'●) git switch branch name
//when we switch to a branch we get to see

# Git Branches Complete Guide

# What is a Git Branch?

A Git branch is an independent line of development inside a repository.

Think of a branch as:

- a separate timeline
- a movable pointer to commits
- an isolated workspace

Branches allow developers to work on features independently without affecting the main codebase.

---

# Why Branches Exist

Without branches:

- everyone edits same code
- features mix together
- bugs can easily break production

With branches:

- features stay isolated
- experimentation becomes safe
- collaboration becomes easier
- code reviews become cleaner

---

# Basic Understanding

Suppose the repository history is:

```txt
A --- B --- C
```

`main` branch points to latest commit:

```txt
main
A --- B --- C
```

Now create a new branch:

```bash
git switch -c feature-auth
```

Result:

```txt
main
A --- B --- C
               ↑
        feature-auth
```

Both branches point to same latest commit initially.

So both branches show same code.

---

# Most Important Concept

A branch is NOT:

- a separate folder
- a separate repository
- a copy of project files

A branch IS:

- a pointer to a commit

---

# When Do Branches Become Different?

Only after new commits are added.

Example:

```txt
main
A --- B --- C

feature-auth
             \
              D --- E
```

Now `feature-auth` contains additional commits.

So code becomes different.

---

# What Happens When You Switch Branches?

Switching branches changes your working directory.

Example:

## `main`

```txt
src/
package.json
```

## `feature-auth`

```txt
src/
auth/
package.json
```

When you switch:

```bash
git switch feature-auth
```

Git changes files in your folder automatically.

Now you see:

```txt
src/
auth/
package.json
```

---

# Important Mental Model

Switching branch means:

> "Show me the project exactly as it exists at this branch's latest commit."

---

# Creating Branches

## Create branch from current branch

```bash
git switch -c feature-payment
```

This creates branch from CURRENT commit.

---

# Example

Suppose:

```txt
main
A --- B

feature-auth
      \
       C --- D
```

Currently on:

```txt
feature-auth
```

Now run:

```bash
git switch -c feature-chat
```

Result:

```txt
main
A --- B

feature-auth
      \
       C --- D
                ↑
          feature-chat
```

`feature-chat` starts from commit `D`.

---

# Important Rule

New branch always starts from:

- current checked-out commit

unless explicitly specified otherwise.

---

# Creating Branch From Another Branch

You do NOT need to switch first.

Syntax:

```bash
git switch -c <new-branch> <starting-branch>
```

Example:

```bash
git switch -c feature-payment main
```

Even if currently on another branch, `feature-payment` starts from `main`.

---

# Visual Example

Suppose:

```txt
main
A --- B

feature-auth
      \
       C --- D
```

Currently on `feature-auth`.

Now:

```bash
git switch -c feature-payment main
```

Result:

```txt
main
A --- B
      \
       feature-payment

feature-auth
      \
       C --- D
```

---

# Viewing Branches

## Local branches

```bash
git branch
```

---

## All branches including remote

```bash
git branch -a
```

---

# Remote vs Local Branches

## Remote branches

Exist on GitHub:

```txt
origin/main
origin/feature-auth
```

## Local branches

Exist on your machine:

```txt
main
feature-auth
```

---

# Cloning Repositories With Multiple Branches

Suppose GitHub repo has:

```txt
main
feature-auth
feature-chat
```

Clone repository:

```bash
git clone <repo-url>
```

Git downloads:

- all commits
- all branches
- all history

BUT checks out only default branch (usually `main`).

---

# Why Only One Branch Appears?

After clone:

```bash
git branch
```

Output:

```txt
* main
```

Because only `main` is checked out locally.

---

# Viewing Remote Branches

```bash
git branch -a
```

Output:

```txt
* main
  remotes/origin/main
  remotes/origin/feature-auth
  remotes/origin/feature-chat
```

---

# Switching to Remote Branch

```bash
git switch feature-auth
```

Git automatically:

- creates local branch
- tracks remote branch
- switches working directory

---

# Creating Branch From Specific Commit

You can even start branch from exact commit.

Example:

```bash
git switch -c experiment a1b3c9d
```

---

# Real Professional Workflow

Usually developers do:

```bash
git switch main
git pull

git switch -c feature-new
```

This ensures new branch starts from latest clean `main`.

---

# Good Branch Naming

Good:

```txt
feature-auth
feature-payment
bugfix-navbar
refactor-order-service
```

Bad:

```txt
new
test
branch1
```

---

# Best Practices

## 1. One branch = one feature

Good:

```txt
feature-chat
feature-payment
```

Bad:

```txt
feature-everything
```

---

## 2. Keep branches short-lived

Long-lived branches create huge merge conflicts.

---

## 3. Frequently sync with main

```bash
git switch feature-auth
git merge main
```

---

## 4. Never directly experiment on main

Use feature branches.

---

# Useful Commands Summary

## Create branch

```bash
git switch -c feature-auth
```

## Switch branch

```bash
git switch feature-auth
```

## List branches

```bash
git branch
```

## View all branches

```bash
git branch -a
```

## Delete branch

```bash
git branch -d feature-auth
```

---

# Final Mental Model

A branch is simply:

```txt
a pointer to a commit
```

Creating a branch means:

```txt
create new pointer to current commit
```

Switching branches means:

```txt
load a different snapshot of the project
```


# if we  switch from a branch to another without commiting we need to ``git stash`` the changes of this branch and when we comeback we can do ``git stash pop``