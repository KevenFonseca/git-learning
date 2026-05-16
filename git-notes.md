# Git Commands for Beginners

## Getting Started
- `git --version` - Show the installed Git version.
- `git config --global user.name "Your Name"` - Set your global Git username.
- `git config --global user.email "your.email@example.com"` - Set your global Git email address.
- `git help <command>` - Show help for a specific Git command (for example `git help commit`).

## Repository Setup
- `git init` - Initialize a new Git repository in the current directory.
- `git clone <url>` - Clone a remote repository to your local machine.
- `git clone -o <name> <url>` - Clone a remote repository and name the remote instead of using the default `origin`.

## Status and History
- `git status` - Show the working tree status, including modified, staged, and untracked files.
- `git log` - Show the commit history for the current branch.
- `git log --oneline` - Show a compact commit history with one commit per line.

## Staging and Committing
- `git add <file>` - Stage a specific file for the next commit.
- `git add .` - Stage all changed files in the current directory and its subdirectories.
- `git commit -m "<message>"` - Create a new commit with the given message.
- `git diff` - Show unstaged differences between the working directory and the index.
- `git diff --staged` - Show staged differences between the index and the last commit.

## Undoing Changes
- `git restore <file>` - Restore a file in the working directory to the version last committed or staged.
- `git restore --staged <file>` - Unstage a file without changing the working tree.
- `git reset <file>` - Unstage a file and leave its working tree changes intact.
- `git reset` - Reset the staging area to match the last commit, without touching working directory changes.
- `git restore <file> --source <commit>` - Restore a file from a specific commit into the working directory.
- `git checkout <commit> -- <file>` - Restore a file from a specific commit into the working directory (older syntax).

## File Operations
- `git mv <old> <new>` - Move or rename a file and stage the change.
- `git rm <file>` - Remove a file from the working directory and stage its removal.
- `git rm --cached <file>` - Remove a file from the index but keep it in the working directory.

## Branching
- `git branch` - List all local branches.
- `git branch <name>` - Create a new branch locally.
- `git checkout <branch>` - Switch to an existing branch.
- `git checkout -b <new-branch-name>` - Create a new branch and switch to it.
- `git checkout -b <branch> <remote>/<branch>` - Create a local branch tracking a remote branch and switch to it.
- `git branch -d <branch>` - Delete a branch if it has been merged.
- `git branch -D <branch>` - Force delete a branch even if it is not merged.
- `git merge <branch>` - Merge the specified branch into the current branch.

## Rebasing
- `git rebase <branch>` - Rebase the current branch onto the specified branch.
- `git rebase -i <commit>` - Start an interactive rebase to edit, squash, or reorder commits.
- `git rebase --continue` - Continue the rebase after resolving conflicts.
- `git rebase --abort` - Abort the rebase and return to the original state.
- `git rebase --skip` - Skip the current patch during a rebase.

## Remote Operations
- `git remote` - List configured remote repositories.
- `git remote -v` - List remotes with their fetch and push URLs.
- `git remote add <name> <url>` - Add a named remote repository.
- `git remote show <remote>` - Show detailed information about a remote.
- `git fetch <remote>` - Fetch updates from the remote without merging.
- `git pull <remote> <branch>` - Fetch from the remote and merge the specified branch into the current branch.
- `git push <remote> <branch>` - Push local commits to the remote branch.
- `git push <remote> --delete <branch>` - Delete a branch on the remote repository.

## Tags
- `git tag` - List local tags.
- `git tag -l` - List tags matching a pattern.
- `git tag <tagname>` - Create a lightweight tag.
- `git tag -a <tagname> -m "<message>"` - Create an annotated tag with a message.
- `git tag -a <tagname> <commit>` - Create an annotated tag on a specific commit.
- `git show <tagname>` - Show tag details and the tagged commit.
- `git tag -d <tagname>` - Delete a local tag.
- `git push <remote> <tagname>` - Push a local tag to the remote.
- `git push <remote> --tags` - Push all local tags to the remote.
- `git push <remote> --delete <tagname>` - Delete a tag on the remote.

## Ignoring Files
- Create a `.gitignore` file to list files and directories that should be excluded from version control.
- Use patterns in `.gitignore` to ignore generated files, build artifacts, logs, dependency folders, and sensitive config files.


