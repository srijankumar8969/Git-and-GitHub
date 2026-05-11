``rebasing means deleating the history of a branch completely and adding it into the new one``
``this is done to make the history look clean``
``git sees these new commits as entirely new commits this can create conflict if someone already has those older commits and tries to push``
``switch to the branch to be rebased and use command ``
# git rebase main //for rebasing to main

# Git Rebase Short Notes

# What is Rebase?

Rebase means:

> taking commits from one branch and replaying them on top of another branch.

It is mainly used to:

- update feature branches
- keep history clean
- avoid unnecessary merge commits

---

# Basic Example

Initial history:

```txt
main
A --- B

feature
      \
       C --- D
```

Now `main` gets updated:

```txt
main
A --- B --- E

feature
      \
       C --- D
```

Feature branch is now behind.

---

# Rebase

While on feature branch:

```bash
git rebase main
```

Git does:

1. temporarily removes commits `C` and `D`
2. moves feature branch to latest `main`
3. reapplies commits `C` and `D`

Result:

```txt
A --- B --- E --- C' --- D'
```

---

# Important Understanding

After rebase:

```txt
C != C'
D != D'
```

Git recreates commits with new hashes.

So rebase rewrites history.

---

# Merge vs Rebase

## Merge

```txt
        C --- D
       /       \
A --- B --- E --- M
```

- preserves exact history
- creates merge commit

---

## Rebase

```txt
A --- B --- E --- C' --- D'
```

- cleaner linear history
- rewrites commits

---

# Most Common Professional Workflow

Update feature branch from latest main:

```bash
git fetch origin
git rebase origin/main
```

---

# Rebase Conflicts

If conflicts occur:

1. fix files manually
2. stage changes

```bash
git add .
```

3. continue rebase

```bash
git rebase --continue
```

---

# Abort Rebase

```bash
git rebase --abort
```

Returns branch to previous state.

---

# Skip Problematic Commit

```bash
git rebase --skip
```

---

# Interactive Rebase

Used to:

- squash commits
- rename commits
- delete commits
- reorder commits

Command:

```bash
git rebase -i HEAD~3
```

Meaning:

```txt
Interactively edit last 3 commits
```

---

# Squashing Example

Before:

```txt
Added auth routes
Fixed typo
Minor validation fix
```

Interactive rebase:

```txt
pick   Added auth routes
squash Fixed typo
squash Minor validation fix
```

Result:

```txt
One clean commit
```

---

# Golden Rule of Rebase

Safe to rebase:

✅ local feature branches

Avoid rebasing:

❌ shared/public branches already pushed

because rebasing rewrites commit history.

---

# Important Commands

## Rebase onto main

```bash
git rebase main
```

---

## Continue after conflict

```bash
git rebase --continue
```

---

## Abort rebase

```bash
git rebase --abort
```

---

## Skip commit

```bash
git rebase --skip
```

---

## Interactive rebase

```bash
git rebase -i HEAD~3
```

---

# Final Mental Model

Rebase means:

```txt
Take my commits
temporarily remove them
move to latest branch state
replay commits again
```

Result:

```txt
clean linear history
```