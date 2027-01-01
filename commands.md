# Git for DevOps – Practical Notes

## 1. Check the current directory and Git status

```bash
git status
pwd
```

- `git status` shows the current branch and the state of tracked/untracked files.
- `pwd` prints the current working directory.

## 2. Create and open a project directory

```bash
mkdir git-for-devops
cd git-for-devops
pwd
```

- `mkdir git-for-devops` creates a directory named `git-for-devops`.
- `cd git-for-devops` moves into that directory.
- `pwd` confirms the current location.

## 3. Create, view, list, and delete a file

```bash
vim hello.txt
cat hello.txt
ls -l
rm hello.txt
ls -l
```

- `vim hello.txt` opens or creates `hello.txt` in the Vim editor. Press `i` to insert text, then `Esc`, type `:wq`, and press Enter to save and exit.
- `cat hello.txt` displays the file's contents.
- `ls -l` lists files with details such as permissions, owner, size, and modification time.
- `rm hello.txt` deletes the file.

## 4. Initialize a Git repository

```bash
git init
ls
ls -a
git status
```

- `git init` initializes a new Git repository in the current directory.
- `ls` lists ordinary files and directories.
- `ls -a` also displays hidden files, including the `.git` directory.
- `git status` displays the repository's current state.

## 5. Create files and stage them

```bash
touch hello.txt
touch nibbi.txt
git add nibbi.txt
git status

touch nibba.txt
git add nibba.txt
git status
```

- `touch filename` creates an empty file if it does not already exist.
- `git add filename` stages a file so it can be included in the next commit.
- `git status` shows which files are untracked, modified, or staged.

**Important:** In the original command history, `git add nibbi.txt` was run before `nibbi.txt` was created. That first attempt would fail because Git could not find the file. Create the file first, then run `git add`.

## 6. Remove a file from staging

```bash
git rm --cached nibba.txt
git status
git add nibba.txt
git status
```

- `git rm --cached nibba.txt` removes the file from Git's staging area but keeps the file in the working directory.
- `git add nibba.txt` stages it again.

**Correction:** The original history used `git rm --cache nibba.txt`. The correct option is `--cached` (with a `d`).

## 7. Commit the staged files

```bash
git commit -m "adding nibba nibbi"
```

- `git commit` saves the staged changes as a commit in the repository.
- `-m` supplies a message describing the commit.

A commit includes only changes that have been staged with `git add`.

## 8. Restore a deleted tracked file

```bash
rm nibbi.txt
ls
git status
git restore nibbi.txt
ls
```

- `rm nibbi.txt` deletes the file from the working directory.
- `git status` reports the deletion.
- `git restore nibbi.txt` restores the file to the version in the index (normally the latest staged/committed version).

## 9. View commit history

```bash
git log
```

- `git log` displays the commit history, including commit IDs, authors, dates, and messages.
- Press `q` to exit the log screen.

## 10. Append content to a file

```bash
cat >> nibbi.txt
```

Type the content you want to append, then press `Ctrl+D` to finish input.

```bash
cat nibbi.txt
git status
git add nibbi.txt
git commit -m "added changes"
git log
```

- `cat >> nibbi.txt` appends typed content to the end of the file. It does not replace existing content.
- `cat nibbi.txt` displays the file.
- `git add nibbi.txt` stages the update.
- `git commit -m "added changes"` records the update in Git history.

## 11. Create and switch to a branch

```bash
git branch
git checkout -b dev
```

- `git branch` lists local branches. The `*` indicates the current branch.
- `git checkout -b dev` creates a branch named `dev` and switches to it.

The modern equivalent is:

```bash
git switch -c dev
```

## 12. Make a commit on the dev branch

```bash
cat >> nibbu.txt
```

Type the content you want to add, then press `Ctrl+D`.

```bash
git add nibbu.txt
git commit -m "Adding nibbu"
git status
git log
```

- These commands create/update `nibbu.txt`, stage it, and commit it on the currently checked-out `dev` branch.
- `git status` checks whether the working tree is clean.

## 13. Switch between branches

```bash
git switch master
git branch
git log
```

- `git switch master` switches to the `master` branch.
- `git branch` lists the branches and shows the current branch.
- `git log` displays the commit history reachable from the current branch.

If your repository's default branch is named `main` rather than `master`, use `git switch main`.

## 14. Understand the remaining history commands

```bash
git checkout master
git history
history
```

- `git checkout master` also switches to the `master` branch (the `git switch` command is the newer, clearer option for switching branches).
- `git history` is not a standard Git command, so it normally returns an error.
- `history` is a shell command (commonly available in Bash) that displays previously entered terminal commands. It is not the same as `git log`.

**Note about the original command:** `git commit -m "changes in dev branch"` was run after switching to `master`. A commit is created only if there are staged changes. If there are no staged changes, Git reports that there is nothing to commit. To commit the `nibbu.txt` change on `dev`, switch back to `dev`, stage the change if needed, and commit there.

## Quick Git command revision

| Command | Purpose |
|---|---|
| `git init` | Initialize a Git repository |
| `git status` | Check repository status |
| `git add filename` | Stage a file |
| `git add .` | Stage changes in the current directory and its subdirectories |
| `git rm --cached filename` | Unstage a tracked file while keeping it locally |
| `git commit -m "message"` | Create a commit |
| `git restore filename` | Restore a file's working-tree contents |
| `git log` | View commit history |
| `git branch` | List branches |
| `git checkout -b branch-name` | Create and switch to a branch |
| `git switch branch-name` | Switch branches |
| `git switch -c branch-name` | Create and switch to a branch |
| `history` | Show shell command history |

## Important Git concepts

- **Working directory:** The folder where you create and edit files.
- **Staging area (index):** The place where you prepare changes for the next commit.
- **Repository:** The Git-managed project and its commit history, stored in the hidden `.git` directory.
- **Commit:** A saved snapshot of staged changes.
- **Branch:** An independent line of development. Branches make it possible to work on features without directly changing another branch.
- **Untracked file:** A file Git knows exists but is not tracking yet.
- **Tracked file:** A file already known to Git.

### Basic Git workflow

```text
Working Directory
       |
       | git add
       v
 Staging Area
       |
       | git commit
       v
 Git Repository
```
