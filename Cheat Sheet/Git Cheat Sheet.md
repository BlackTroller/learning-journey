# 📝 Git Cheat Sheet

Quick reference guide for the most used Git commands.
## Basic Commands
```bash
# Check the status of your files
git status
# Add files to the staging area
git add .
# Record changes locally with a message
git commit -m "feat: description of changes"
# Send changes to the remote server
git push
# Fetch and merge changes from the remote server
git pull
```

## Branching & Navigation

```bash
# List local branches
git branch
# Create and switch to a new branch
git checkout -b <branch-name>
# Switch to an existing branch
git checkout <branch-name>
# Merge another branch into the current one
git merge <branch-name>
# Delete a local branch
git branch -d <branch-name>
```

## History & Troubleshooting

```bash
# View commit history in one line
git log --oneline
# Change the last commit message
git commit --amend -m "new message"
# Undo the last commit (keeping files in the folder)
git reset --soft HEAD~1
# Remove a file from Git but keep it on your PC
git rm --cached <file>
# Remove untracked files and directories
git clean -df
```

## Remote Management

```bash
# List remote repository URLs
git remote -v
# Change the remote URL (e.g., HTTPS to SSH)
git remote set-url origin git@github.com:USER/REPO.git
# Remove connection to a remote repository
git remote remove origin
```

