# Useful Git Commands

A quick reference of common Git commands with explanations of what they do and when to use them.

## Setup & Configuration

### `git config --global user.name "Your Name"`
Sets the name that will be attached to your commits globally (for every repo on your machine).

### `git config --global user.email "you@example.com"`
Sets the email attached to your commits. GitHub matches this to your account to show your avatar on commits.

### `git init`
Initializes a new, empty Git repository in the current directory (creates a `.git` folder).

### `git clone <url>`
Downloads a copy of a remote repository (including its full history) to your local machine.

```bash
git clone https://github.com/user/repo.git
```

## Checking Status & History

### `git status`
Shows the current state of your working directory: staged, unstaged, and untracked files. Run this often.

### `git log`
Shows the commit history for the current branch.

```bash
git log --oneline --graph --decorate   # compact, visual history
git log -p -- <file>                   # show changes made to a specific file over time
```

### `git diff`
Shows unstaged changes (differences between working directory and the last commit).

```bash
git diff                # unstaged changes
git diff --staged       # staged changes not yet committed
git diff main..feature  # differences between two branches
```

### `git show <commit>`
Shows the details (metadata + diff) of a specific commit.

## Staging & Committing

### `git add <file>`
Stages a file, marking it to be included in the next commit.

```bash
git add file.txt     # stage a single file
git add .             # stage everything in the current directory
git add -p            # interactively stage specific chunks (hunks) of changes
```

### `git commit -m "message"`
Records the staged changes as a new commit with a message describing what changed and why.

```bash
git commit -m "Fix null pointer in login handler"
git commit --amend            # edit the most recent commit (message or content)
git commit --amend --no-edit  # add staged changes to the last commit without changing its message
```

> ⚠️ Avoid amending or force-pushing commits that have already been pushed and shared with others.

### `git restore <file>`
Discards uncommitted changes in the working directory, reverting the file back to the last commit.

```bash
git restore file.txt        # discard unstaged changes
git restore --staged file.txt  # unstage a file (keep the changes, just remove from staging)
```

## Branching

### `git branch`
Lists local branches. The current branch is marked with `*`.

```bash
git branch              # list local branches
git branch -a           # list all branches, including remote-tracking ones
git branch <name>       # create a new branch
git branch -d <name>    # delete a branch (safe, only if merged)
git branch -D <name>    # force-delete a branch (even if unmerged)
```

### `git switch <branch>` / `git checkout <branch>`
Switches your working directory to another branch.

```bash
git switch feature-branch
git switch -c new-branch     # create and switch in one step
git checkout feature-branch  # older, more general-purpose alternative to switch
```

### `git merge <branch>`
Merges the specified branch's changes into your current branch, creating a merge commit if histories have diverged.

```bash
git checkout main
git merge feature-branch
```

### `git rebase <branch>`
Replays your current branch's commits on top of another branch, producing a linear history instead of a merge commit.

```bash
git rebase main
git rebase -i HEAD~3   # interactive rebase to squash/reorder/edit the last 3 commits
```

> ⚠️ Never rebase commits that have already been pushed and shared with others — it rewrites history.

## Working with Remotes

### `git remote -v`
Lists the remote repositories configured for your local repo (e.g., `origin`).

### `git fetch`
Downloads new commits/branches from the remote without merging them into your local branches.

### `git pull`
Fetches from the remote and merges (or rebases) the changes into your current branch.

```bash
git pull                # fetch + merge
git pull --rebase       # fetch + rebase (keeps history linear)
```

### `git push`
Uploads your local commits to the remote repository.

```bash
git push origin main
git push -u origin feature-branch   # push and set upstream tracking, so future `git push` alone works
git push --force-with-lease         # safer alternative to --force; fails if remote has new commits you haven't seen
```

## Undoing Things

### `git reset`
Moves the current branch pointer, optionally changing staged/working files. Useful for undoing commits.

```bash
git reset --soft HEAD~1   # undo last commit, keep changes staged
git reset --mixed HEAD~1  # undo last commit, keep changes unstaged (default)
git reset --hard HEAD~1   # undo last commit and DISCARD all changes (destructive)
```

### `git revert <commit>`
Creates a new commit that undoes the changes from a specific commit, without rewriting history. Safe for shared/pushed commits.

```bash
git revert HEAD          # revert the most recent commit
git revert <commit-hash>
```

### `git stash`
Temporarily shelves uncommitted changes so you can switch context (e.g., branches), then reapply them later.

```bash
git stash              # stash current changes
git stash -u            # also stash untracked files
git stash list           # view all stashes
git stash pop            # reapply the most recent stash and remove it from the list
git stash apply           # reapply without removing from the list
```

## Inspecting & Debugging

### `git blame <file>`
Shows who last modified each line of a file, and in which commit — useful for tracking down the origin of a bug.

### `git bisect`
Binary-searches through commit history to find which commit introduced a bug.

```bash
git bisect start
git bisect bad              # current commit is broken
git bisect good <commit>    # this earlier commit was known-good
# Git checks out commits for you to test; mark each with `git bisect good` or `git bisect bad`
git bisect reset            # end the session and return to your original branch
```

### `git cherry-pick <commit>`
Applies the changes from a specific commit onto your current branch, without merging the whole branch.

```bash
git cherry-pick abc1234
```

## Tags

### `git tag`
Marks a specific commit, often used for releases (e.g., `v1.0.0`).

```bash
git tag v1.0.0                       # lightweight tag on current commit
git tag -a v1.0.0 -m "Release 1.0"   # annotated tag with a message
git push origin v1.0.0               # push a single tag
git push origin --tags               # push all tags
```

## Handy Combos

```bash
# See what changed in the last commit
git show --stat HEAD

# Undo the last commit but keep the changes to fix and recommit
git reset --soft HEAD~1

# Clean up untracked files/directories (careful — this is destructive)
git clean -nd     # dry run: preview what would be deleted
git clean -fd     # actually delete untracked files and directories

# Find which branches contain a specific commit
git branch --contains <commit-hash>
```
