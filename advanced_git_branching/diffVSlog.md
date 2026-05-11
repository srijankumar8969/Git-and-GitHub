# Important Git Log and Diff Commands

# Git Diff Commands

`git diff` shows code differences between files, commits, branches, or staging areas.

---

# Show Unstaged Changes

```bash
git diff
```

Shows changes made in working directory that are NOT staged yet.

---

# Show Staged Changes

```bash
git diff --staged
```

OR:

```bash
git diff --cached
```

Shows changes that are staged and ready for commit.

---

# Compare Two Branches

```bash
git diff main feature-auth
```

Shows code differences between two branches.

---

# Compare Two Commits

```bash
git diff commit1 commit2
```

Example:

```bash
git diff a1b3c9d b2c4d5e
```

Shows changes between two commits.

---

# Compare Specific File

```bash
git diff file.js
```

Shows unstaged changes in a particular file.

---

# Show Only File Names Changed

```bash
git diff --name-only
```

Shows only names of changed files.

---

# Show Summary of Changes

```bash
git diff --stat
```

Displays file-wise change statistics.

Example:

```txt
app.js | 10 +++++-----
auth.js | 5 +++++
```

---

# Compare Current Branch With Remote

```bash
git diff main origin/main
```

Shows difference between local and remote branch.

---

# Git Log Commands

`git log` shows commit history.

---

# Full Commit History

```bash
git log
```

Shows detailed commit history.

---

# Compact Commit History

```bash
git log --oneline
```

Shows short hashes and commit messages.

Example:

```txt
a1b3c9d Added auth
f6e2a11 Initial setup
```

---

# Graph View of Branches

```bash
git log --oneline --graph --all
```

Visualizes:

- branches
- merges
- rebases

Very useful for understanding Git history.

---

# Show Last N Commits

```bash
git log -n 5
```

Shows last 5 commits.

---

# Show Commits by One Author

```bash
git log --author="Srijan"
```

Filters commits by author.

---

# Show Commit Changes

```bash
git log -p
```

Shows commit history with diffs.

---

# Show Changed Files in Commits

```bash
git log --stat
```

Displays file-wise statistics for each commit.

---

# One-Line Graph View

```bash
git log --oneline --graph
```

Compact branch visualization.

---

# Show Specific Branch History

```bash
git log feature-auth
```

Shows commits of specific branch.

---

# Show Commits Not in Another Branch

```bash
git log main..feature-auth
```

Shows commits present in `feature-auth` but not in `main`.

---

# Compare Local vs Remote Commits

```bash
git log main..origin/main --oneline
```

Shows commits available remotely but missing locally.

---

# Useful Combined Command

```bash
git log --oneline --graph --decorate --all
```

Shows:

- branch structure
- commit graph
- branch names
- HEAD positions

One of the most useful Git visualization commands.

---

# Final Mental Model

## `git diff`

```txt
Shows code differences
```

---

## `git log`

```txt
Shows commit history
```