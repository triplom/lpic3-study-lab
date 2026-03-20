# Git Commands Cheatsheet

**LPI 701-200 DevOps Tools Engineer — Objective 701.3**

---

## Setup & Configuration

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global core.editor vim
git config --global init.defaultBranch main
git config --list                          # Show all config
git config --global --list                 # Show global config
git config user.name                       # Show single value
```

---

## Repository Init & Clone

```bash
git init                        # Initialize new repo
git init myproject              # Init in new directory
git clone <url>                 # Clone remote repo
git clone <url> mydir           # Clone into specific directory
git clone --depth 1 <url>       # Shallow clone (1 commit history)
git clone -b branch <url>       # Clone specific branch
```

---

## Staging & Committing

```bash
git status                      # Working tree status
git status -s                   # Short format

git add file.txt                # Stage file
git add .                       # Stage all changes
git add -p                      # Stage hunks interactively (patch)
git add -u                      # Stage only tracked files

git commit -m "message"         # Commit with message
git commit -am "message"        # Stage tracked + commit
git commit --amend              # Amend last commit (local only!)
git commit --amend --no-edit    # Amend without changing message

git rm file.txt                 # Remove file and stage removal
git rm --cached file.txt        # Untrack file (keep on disk)
git mv old.txt new.txt          # Move/rename file
```

---

## Viewing History & Differences

```bash
git log                         # Full commit history
git log --oneline               # Compact: hash + message
git log --oneline --graph       # With branch graph
git log --oneline --graph --all # All branches
git log -n 5                    # Last 5 commits
git log --since="2 weeks ago"
git log --author="Alice"
git log -- path/to/file         # History for file
git log main..feature           # Commits in feature not in main

git diff                        # Unstaged changes
git diff --staged               # Staged changes
git diff HEAD                   # All changes vs last commit
git diff main..feature          # Between branches
git diff abc123..def456         # Between commits

git show abc123                 # Show commit details
git show HEAD                   # Show last commit
git show HEAD:file.txt          # Show file at commit
```

---

## Branching

```bash
git branch                      # List local branches
git branch -a                   # List all (including remote)
git branch -v                   # List with last commit

git branch feature              # Create branch
git checkout feature            # Switch to branch
git checkout -b feature         # Create and switch
git switch feature              # Switch (modern)
git switch -c feature           # Create and switch (modern)

git branch -d feature           # Delete branch (safe)
git branch -D feature           # Force delete

git branch -m old-name new-name # Rename branch
```

---

## Merging

```bash
git merge feature               # Merge feature into current branch
git merge --no-ff feature       # Merge with merge commit (no fast-forward)
git merge --ff-only feature     # Only merge if fast-forward possible
git merge --squash feature      # Squash all commits into one
git merge --abort               # Abort merge in progress

# After conflict:
# 1. Edit files to resolve conflicts
# 2. git add <resolved-files>
# 3. git commit
```

**Conflict markers:**
```
<<<<<<< HEAD
current branch content
=======
incoming branch content
>>>>>>> feature
```

---

## Rebasing

```bash
git rebase main                 # Rebase current branch onto main
git rebase -i HEAD~3            # Interactive rebase last 3 commits
git rebase --abort              # Abort rebase
git rebase --continue           # Continue after resolving conflict
git rebase --skip               # Skip current commit

# Interactive rebase commands (in editor):
# pick   - use commit as-is
# reword - use commit but edit message
# edit   - use commit but stop to amend
# squash - combine with previous commit
# fixup  - like squash but discard message
# drop   - remove commit
```

**Rebase vs Merge:**
- `merge` — preserves full history; adds merge commit
- `rebase` — linear history; rewrites commits; never rebase shared branches!

---

## Remote Repositories

```bash
git remote -v                   # List remotes
git remote add origin <url>     # Add remote
git remote remove origin        # Remove remote
git remote rename origin upstream

git fetch                       # Download remote changes (no merge)
git fetch origin
git fetch --all                 # Fetch all remotes

git pull                        # fetch + merge
git pull --rebase               # fetch + rebase (cleaner)
git pull origin main

git push origin main            # Push branch
git push -u origin feature      # Push and set upstream
git push --tags                 # Push all tags
git push origin --delete feature # Delete remote branch
git push --force-with-lease     # Safe force push (checks for remote changes)
```

---

## Tags

```bash
git tag                         # List tags
git tag v1.0.0                  # Create lightweight tag
git tag -a v1.0.0 -m "Release"  # Create annotated tag
git tag -a v1.0.0 abc123        # Tag specific commit

git show v1.0.0                 # Show tag info
git checkout v1.0.0             # Checkout tag (detached HEAD)

git push origin v1.0.0          # Push specific tag
git push origin --tags          # Push all tags

git tag -d v1.0.0               # Delete local tag
git push origin --delete v1.0.0 # Delete remote tag
```

---

## Stashing

```bash
git stash                       # Stash current changes
git stash push -m "WIP: feature" # Stash with message
git stash --include-untracked   # Include untracked files

git stash list                  # List stashes
git stash show stash@{0}        # Show stash diff
git stash pop                   # Apply latest + remove from stash
git stash apply stash@{1}       # Apply specific stash (keep in list)
git stash drop stash@{0}        # Remove stash
git stash clear                 # Remove all stashes

git stash branch feature stash@{0}  # Create branch from stash
```

---

## Undoing Changes

```bash
# Discard working directory changes
git checkout -- file.txt         # Restore file (old syntax)
git restore file.txt             # Restore file (modern)
git restore .                    # Restore all files

# Unstage files
git reset HEAD file.txt          # Unstage (old syntax)
git restore --staged file.txt    # Unstage (modern)

# Undo commits (keeps changes)
git reset HEAD~1                 # Undo last commit, keep staged
git reset --soft HEAD~1          # Undo last commit, keep staged
git reset --mixed HEAD~1         # Undo last commit, keep unstaged
git reset --hard HEAD~1          # Undo last commit, DISCARD changes!

# Revert (safe for shared branches — creates new commit)
git revert HEAD                  # Revert last commit
git revert abc123                # Revert specific commit
git revert HEAD~3..HEAD          # Revert range of commits

# Cherry-pick (apply specific commit)
git cherry-pick abc123           # Apply commit to current branch
git cherry-pick abc123..def456   # Apply commit range
```

---

## Submodules

```bash
git submodule add <url> path/to/submodule
git submodule init
git submodule update
git submodule update --init --recursive
git clone --recurse-submodules <url>

git submodule foreach git pull origin main
git submodule status
```

---

## .gitignore Patterns

```gitignore
# Ignore specific file
secrets.env

# Ignore by extension
*.log
*.tmp

# Ignore directory
node_modules/
dist/
.git/

# Ignore all .txt in any subdirectory
**/*.txt

# Negate (do NOT ignore)
!important.log

# Ignore in root only
/config.env

# Ignore only directories (trailing slash)
build/
```

```bash
git check-ignore -v file.txt    # Debug why file is ignored
git ls-files --ignored --exclude-standard  # List all ignored files
git clean -fd                   # Remove untracked files and dirs
git clean -fdn                  # Dry run
```

---

## Git Workflows

### Feature Branch Workflow
```bash
git checkout -b feature/my-feature main
# ... work ...
git add . && git commit -m "Add my feature"
git push -u origin feature/my-feature
# Create Pull Request → merge to main
git checkout main && git pull
git branch -d feature/my-feature
```

### Gitflow
```
main        — production releases (tagged)
develop     — integration branch
feature/*   — new features (branch from develop)
release/*   — release prep (from develop, merge to main+develop)
hotfix/*    — urgent fixes (from main, merge to main+develop)
```

### Trunk-Based Development
```
main        — always deployable
feature/*   — short-lived (< 1 day ideally)
# Merge frequently via PR; use feature flags for incomplete features
```

---

## Useful Aliases

```bash
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.unstage "restore --staged"
```

---

## Key Files

| File | Location | Purpose |
|------|----------|---------|
| `.git/config` | Repo root | Repo-level git config |
| `.git/HEAD` | Repo root | Current branch/commit ref |
| `.git/COMMIT_EDITMSG` | Repo root | Last commit message |
| `.gitignore` | Repo root | Ignored files (committed) |
| `.gitattributes` | Repo root | File attributes (line endings, diff) |
| `~/.gitconfig` | Home dir | Global user config |
| `~/.git/info/exclude` | Repo | Local ignore (not committed) |
