# Terminal, Git and GitHub

My notes from the first section of my SDE to AI engineer roadmap.

## Terminal

The terminal is just the window. The shell is the program inside it that reads what I type and runs it. My Mac uses `zsh`, most Linux servers use `bash`, and the basics are the same.

In a command, the first word is the program and everything after it is an argument. So in `ls -l Documents`, `ls` is the program, `-l` changes how it behaves, and `Documents` is what it works on.

### Moving around

```bash
pwd          # where am I
ls           # what's here
ls -la       # same, with hidden files and details
cd folder    # go in
cd ..        # go up
cd ~         # go home
```

A path starting with `/` is absolute and works from anywhere. Anything else is relative, so it depends on where I am. If a path fails, I check `pwd` first.

### Files

```bash
mkdir name       # make a folder
touch file.txt   # make an empty file
cp a.txt b.txt   # copy
mv a.txt b.txt   # rename or move
rm file.txt      # delete
rm -r folder     # delete a folder
cat file.txt     # print it
less file.txt    # read a long file, q to quit
tail -f app.log  # watch a log live
```

`rm` doesn't use the Trash. Once it's gone, it's gone.

### Saving and joining output

- `>` writes to a file and replaces what was there
- `>>` adds to the end
- `|` sends the output of one command into the next
- `&&` runs the next command only if the first one worked

```bash
echo "hello" > note.txt
echo "world" >> note.txt
sort names.txt | uniq -c | sort -nr | head -n 10   # 10 most common lines
```

### Searching

```bash
grep -ri "todo" .      # find text inside files
find . -name "*.py"    # find files by name
```

### Environment variables and PATH

`export NAME=value` sets a variable that programs can read. This is how API keys are usually passed.

`PATH` is the list of folders the shell searches for programs. "command not found" means it isn't installed, or its folder isn't in `PATH`.

### Permissions

`ls -l` shows something like `-rwxr-xr--`. That's read, write and run for the owner, then the group, then everyone else.

```bash
chmod +x script.sh   # make it runnable
chmod 600 key.pem    # only I can read and write it
```

### Running programs

```bash
Ctrl + C         # stop it
lsof -i :8000    # what's using this port
kill PID         # ask it to stop
kill -9 PID      # force it
```

### SSH

`ssh user@server` logs in to another machine. The private key stays on my laptop and the `.pub` key goes on the server.

### Shortcuts

`Tab` completes names, `↑` brings back the last command, and `Ctrl + R` searches old ones.

## Git

Git saves snapshots of a project, so I can go back or try things safely. Each snapshot is a commit. A branch is just a name pointing to a commit, and HEAD is where I am right now.

A change goes through three places:

```text
working folder  ->  git add  ->  staging  ->  git commit  ->  repository
```

Staging lets me pick what goes into a commit, instead of saving everything at once.

### Every day

```bash
git status
git diff
git add .
git commit -m "Fix crash on empty CSV rows"
git push
git log --oneline --graph --all
```

One idea per commit, and a message that says what it does.

### Branches

```bash
git switch -c add-login   # create and move to it
git switch main           # go back
git merge add-login       # bring the work in
git branch -d add-login   # delete it
```

`git checkout -b` is the older way to do the same thing.

### Merge conflicts

These happen when both branches change the same lines. Git marks the spot:

```text
<<<<<<< HEAD
my version
=======
the other version
>>>>>>> add-login
```

To fix it: keep what I want, delete the three marker lines, then `git add` and `git commit`. `git merge --abort` backs out.

### Undoing

```bash
git restore file             # throw away my edits
git restore --staged file    # unstage, keep the edits
git commit --amend           # fix the last commit
git reset --soft HEAD~1      # undo the last commit, keep the work
git revert <commit>          # cancel a commit that's already pushed
git reflog                   # find a commit I lost
```

`revert` adds a new commit, so it's safe after pushing. `reset` rewrites history, so only before pushing.

### Working with GitHub

```bash
git clone <url>
git remote add origin <url>
git push -u origin main
git fetch    # download, don't touch my files
git pull     # fetch + merge
```

If a push is rejected, GitHub has commits I don't have. Pull first, then push.

### Good to know

- `git stash` puts unfinished work aside, and `git stash pop` brings it back
- `git rebase main` replays my commits on top of the latest main. Cleaner history, but never on commits other people use
- `git cherry-pick <commit>` copies one commit over
- Detached HEAD means I'm on a commit, not a branch. `git switch main` gets me out

### .gitignore

```text
.venv/
.env
__pycache__/
.DS_Store
```

If an API key ever gets pushed, deleting the file isn't enough because it stays in the history. Cancel the key and make a new one.

## GitHub

Git is the tool on my laptop. GitHub is the website that hosts the repo and lets people work on it together.

- **Pull request:** asking to merge a branch, so others can review it first
- **Issue:** a bug, task or idea
- **Fork:** my own copy of someone else's repo
- **README:** the front page of the repo

### Pull request flow

1. Create a branch
2. Commit and push it
3. Open a pull request (base is `main`, compare is my branch)
4. Review and fix
5. Merge, then delete the branch
6. `git switch main` and `git pull`

`git push` doesn't accept my GitHub password. It needs VS Code sign-in, `gh auth login` or an SSH key.

## Errors and what they mean

| Error | Fix |
| --- | --- |
| `command not found` | Check the spelling, or install it |
| `No such file or directory` | Wrong folder, so run `pwd` and `ls` |
| `Permission denied` | `chmod +x` if it's my script |
| `not a git repository` | `cd` into the project |
| `failed to push some refs` | `git pull`, then push |
| Stuck in Vim after a commit | `Esc`, `:wq`, Enter |