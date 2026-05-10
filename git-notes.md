# Git Commands for Beginners

## Getting Started
- `git --version` - Check the installed Git version
- `git config --global user.name "Your Name"` - Set your name for commits
- `git config --global user.email "your.email@example.com"` - Set your email for commits
- `git help` - Get help on Git commands

## Repository Setup
- `git init` - Initialize a new Git repository in the current directory
- `git clone <url>` - Clone a remote repository to your local machine

## Checking Status and History
- `git status` - Check the status of files in the repository (modified, staged, untracked)
- `git log` - View the commit history
- `git log --oneline` - View a simplified commit history (one line per commit)

## Staging and Committing
- `git add <file>` - Add a specific file to the staging area
- `git add .` - Add all changes in the current directory to the staging area
- `git commit -m "<message>"` - Create a commit with a descriptive message
- `git diff` - Show differences between the working directory and staging area
- `git diff --staged` - Show differences between staging area and last commit
- `git restore <file>` - Restore a file in the working directory to its last committed state
- `git restore --staged <file>` - Unstage a file, moving it back to the working directory
- `git reset <file>` - Unstage a specific file
- `git reset` - Unstage all files (reset staging area to last commit)

## File Operations
- `git mv <old> <new>` - Move or rename a file
- `git rm <file>` - Remove a file from the repository and working directory
- `git rm --cached <file>` - Remove a file from the staging area but keep it in the working directory

## Branching
- `git branch` - List all branches
- `git branch <name>` - Create a new branch
- `git checkout <branch>` - Switch to an existing branch
- `git checkout -b <new-branch-name>` - Create a new branch and switch to it
- `git branch -d <branch>` - Delete a branch (only if merged)
- `git branch -D <branch>` - Force delete a branch (even if not merged)
- `git merge <branch>` - Merge a branch into the current branch

## Remote Operations
- `git remote` - List remote repositories
- `git remote add <name> <url>` - Add a remote repository
- `git remote -v` - List remotes with their URLs
- `git fetch <remote>` - Fetch all branches and updates from a remote repository
- `git push <remote> <branch>` - Push commits to a remote repository
- `git pull <remote> <branch>` - Fetch and merge changes from a remote repository

## Restoring Files from History
- `git restore <file> --source <commit>` - Restore a file from a specific commit
- `git checkout <commit> <file>` - Same as above, restore a file from a commit

## Ignoring Files
- Create a `.gitignore` file to specify files and folders to exclude from version control


