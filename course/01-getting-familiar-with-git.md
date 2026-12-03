# 1. Getting familiar with Git

## What you'll learn

- How your copy of a project differs from the server's copy
- How to save a change as a commit
- How to share your commits with your team

## The idea

In Synergy, you check a file out of a shared database, change it, and check it
back in. Everyone else can then get your change.

In Git, you **clone** the project, which gives you your own complete copy,
including its history. You can change anything in your copy without affecting
anyone else. Sharing is a separate step that you choose to do.

A change passes through four places:

| Place | What it holds |
|---|---|
| Your files | The files you edit |
| Staged | Changes you've chosen for your next commit |
| Your repo | Commits saved on your computer |
| Server | Commits your team can get |

A **commit** is a saved set of changes with a message that explains them. A
**branch** is a named line of commits. Most projects call their shared branch
`main`.

<!-- demo: edit-commit-push -->

The biggest difference from Synergy is that **committing doesn't share anything**.
Your team sees your commits only after you push them.

## The commands

| Command | What it does |
|---|---|
| `git clone <address>` | Copies a project from the server to your computer |
| `git status` | Shows what you've changed and what's staged |
| `git diff` | Shows changes you haven't staged |
| `git add <file>` | Stages a file for your next commit |
| `git commit -m "<message>"` | Saves the staged changes as a commit |
| `git log --oneline` | Lists commits, newest first |
| `git push` | Sends your commits to the server |
| `git pull --no-rebase --no-edit` | Gets new commits from the server and merges them into yours |

A typical change looks like this:

```bash
git status
git diff
git add pump.adb
git commit -m "Limit pump speed"
git push
```

Run `git status` whenever you're unsure. It never changes anything, and it usually
suggests the next command.

### When someone else pushed first

The server rejects your push if it has commits that you don't. Get those commits,
test the combined code, and push again.

<!-- demo: sharing-a-server -->

## The same steps in VS Code

1. Open the project folder, then select **Source Control** on the left.
2. Select a changed file to see what's different.
3. Select **+** beside the file to stage it.
4. Type a message and select **Commit**.
5. Select **Sync Changes** to send your commit to the server.

**Sync Changes** pulls before it pushes, so it can send combined code that you
haven't tested. If a coworker may have pushed, use the commands above instead.

## Common mistakes

| What happened | What to do |
|---|---|
| Your team can't see your change | Run `git status`. If it says your branch is ahead, run `git push`. |
| Your commit is missing a file | Run `git add` on that file, then make another commit. |
| `git commit` opened an editor you don't know | You left out `-m`. In Vim, press Esc, type `:q!`, and press Enter to cancel. |
| The server rejected your push | Run `git pull --no-rebase --no-edit`, run your tests, and push again. Don't use `--force`. |

## The lab

In [the first-push lab](../labs/first-push/README.md), you'll change a file, commit
it, and push it to a practice server.

## Summary

- Your clone is a complete copy, so you can work without affecting anyone.
- `git add` and `git commit` save a change on your computer.
- `git push` shares it. In the lab, the server had your change only after this step.
- If the server has commits that you don't, pull, test, and push again.
