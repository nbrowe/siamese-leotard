# Command card

When in doubt, run `git status`.

| Every day | |
|---|---|
| `git status` | See where you are and what to do next |
| `git diff` | See changes you haven't staged |
| `git add <file>` | Stage a file |
| `git commit -m "<message>"` | Save what's staged |
| `git push` | Share your commits |
| `git pull` | Get everyone else's |

| Branches | |
|---|---|
| `git switch -c <branch>` | Create a branch |
| `git switch <branch>` | Move to a branch |
| `git push -u origin <branch>` | Share a branch for the first time |
| `git fetch`, then `git merge --no-edit origin/main` | Bring the latest `main` into your branch |

| When something goes wrong | |
|---|---|
| `git restore <file>` | Throw away your edits to a file, for good |
| `git restore --staged <file>` | Unstage a file |
| `git reset --soft HEAD~1` | Undo a commit you haven't pushed |
| `git revert --no-edit <commit>` | Undo a commit you've pushed |
| `git merge --abort` | Cancel a merge |
| `git reflog` | Find lost commits |

| Push rejected? | |
|---|---|
| "fetch first" | `git pull --no-rebase --no-edit`, test, then push |
| "protected branch" | Push to your own branch, then open a merge request |

**Test before you commit a merge. Never use `--force` to get out of trouble.**
