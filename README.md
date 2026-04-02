# Task 7: Cherry-Pick in Git

## Objective

Learn how to use git cherry-pick to apply specific commits from one branch to another:

- Understand when to use cherry-pick
- Apply individual commits to different branches
- Handle cherry-pick conflicts
- Best practices for using cherry-pick effectively

## Setup Instructions

This task is part of the git-fundamentals project. Ensure you have:

- Git installed on your system
- A local git repository initialized in this directory
- Understanding of git commits and branches
- Familiarity with merge conflicts (from Task 4)
- A code editor (VS Code recommended)

## Exercise Overview

Git cherry-pick allows you to apply specific commits from one branch to another. This is useful when you want to apply only certain changes without merging entire branches.

### 1. Understanding Cherry-Pick

**When to Use Cherry-Pick:**

- Applying bug fixes from development to main branch
- Copying specific features between branches
- Recovering lost commits from other branches
- Moving commits between unrelated branches

**Basic Command:**

```bash
git cherry-pick <commit-hash>
```

### 2. Cherry-Picking a Single Commit

**Scenario:** You have a bug fix in a feature branch that you want to apply to the main branch.

```bash
# First, ensure you're on the target branch
git checkout main

# Cherry-pick the specific commit from feature branch
git cherry-pick abc1234
```

This command:
- Creates a new commit on the current branch
- Applies the changes from the specified commit
- Preserves the original commit hash in the history

### 3. Cherry-Picking Multiple Commits

**Apply consecutive commits:**

```bash
git cherry-pick abc1234..def5678
```

**Apply non-consecutive commits:**

```bash
git cherry-pick abc1234 def5678 ghi9012
```

### 4. Handling Cherry-Pick Conflicts

Like merges, cherry-picks can result in conflicts:

```bash
# View cherry-pick status
git status

# After resolving conflicts, continue
git add <resolved-files>
git cherry-pick --continue

# Or to abort the cherry-pick
git cherry-pick --abort
```

**Conflict Example:**

```html
<<<<<<< HEAD (Current Change)
<p>Version A</p>
=======
<p>Version B</p>
>>>>>>> abc1234
```

### 5. Cherry-Pick Options

**Useful flags:**

```bash
# Create a new commit with cherry-pick (default)
git cherry-pick abc1234

# Edit the commit message while cherry-picking
git cherry-pick abc1234 --edit

# Don't commit the changes, just stage them
git cherry-pick abc1234 --no-commit

# Append original author information
git cherry-pick abc1234 --signoff
```

### 6. Best Practices

- **Avoid cherry-picking frequently** - it creates duplicate commits and complicates history
- **Prefer merging** when possible to keep branches in sync
- **Use cherry-pick for exceptional cases** like bug fixes or specific features
- **Document why you're cherry-picking** in commit messages
- **Minimize cherry-picks** to keep repository history clean
