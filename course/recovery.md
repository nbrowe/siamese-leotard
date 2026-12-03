# I broke it

Take a breath. It's hard to lose committed work in Git, and almost everything on this page can be undone.

Find the heading that sounds like your problem. Some fixes depend on whether you've pushed, because once a commit is on the
server, other people may be using it.

## Before you try anything

Run `git status`. It often tells you what's wrong and how to fix it.

Then make a safety copy of your commits. This costs nothing, and you can delete it later with `git branch -D backup`:

```bash
git branch backup
```

If Git says that `backup` already exists, use another name, such as `backup-2`.

A branch saves only what you've committed. If you have edits you care about, copy those files somewhere else too.

**Don't use `--force` to get out of trouble.** It can turn your problem into everyone's problem. The one exception on this page is `git branch
--force`, which changes only your own computer.

## Undo changes you haven't committed

### I want to throw away my edits to a file

```bash
git restore pump.adb
```

**This can't be undone.** The file goes back to the way it was when you last staged or committed it.

### I staged the wrong file

```bash
git restore --staged pump.adb
```

Your edits are still in the file. They just won't be in your next commit.

### I deleted a file

If you haven't committed yet, this brings it back, even if you used `git rm`:

```bash
git restore --staged --worktree pump.adb
```

If the deletion is already in a commit, find that commit, then get the file from the one before it:

```bash
git log --oneline -1 -- pump.adb
git restore --source=<commit>~1 pump.adb
```

Replace `<commit>` with the ID from the first command. The `~1` means "the one before".

## Fix a commit

### My last commit message is wrong

If you haven't pushed:

```bash
git commit --amend -m "A better message"
```

If you've pushed, leave it. A confusing message is better than a confused team.

### I forgot a file in my last commit

If you haven't pushed:

```bash
git add forgotten.adb
git commit --amend --no-edit
```

If you've pushed, add the file in a new commit.

### I want to undo my last commit

<!-- demo: undoing-a-commit -->

If you haven't pushed, this removes the commit but keeps your changes staged, so you can fix them and commit again:

```bash
git reset --soft HEAD~1
```

If you've pushed, make a new commit that does the opposite:

```bash
git revert --no-edit HEAD
git push
```

Everyone's history stays intact, and the change is gone. To undo an older commit, use its ID instead of `HEAD`.

If your last commit is a merge, ask for help first. Neither of these works well on merges.

### I committed to main by mistake

If you've pushed, undo it with `git revert`, as described above. If you haven't, choose where the commit belongs.

**On a new branch:** create one. It takes all of your commits with it:

```bash
git switch -c my-branch
```

**On a branch that already exists:** copy the commit there. If you made several, copy each one by its ID, oldest first:

```bash
git switch my-branch
git cherry-pick main
```

Now run `git log --oneline` and **make sure that all of your commits are listed**. Only then, put `main` back to match the server:

```bash
git branch --force main origin/main
```

## Find lost work

### A commit or a branch has disappeared

<!-- demo: finding-lost-work -->

Git keeps a diary of everywhere you've been. Find the commit in it, then give it a branch:

```bash
git reflog
git branch found-it <commit>
```

To check, run `git log --oneline found-it`. For practice, try the [lost work lab](../labs/lost-work/README.md).

### My stash has disappeared

Run `git stash list`. If it's there, run `git stash pop` to bring it back. If you dropped it by mistake, ask for help soon,
because Git will eventually delete it.

## Get out of something halfway done

### I'm stuck in a merge, a rebase, or a cherry-pick

Cancel it, and go back to where you were before you started.

**This throws away anything you've edited since then, so copy those files somewhere else first.**

| What you're in the middle of | Command |
|---|---|
| A merge or a pull | `git merge --abort` |
| A rebase | `git rebase --abort` |
| A cherry-pick | `git cherry-pick --abort` |
| A revert | `git revert --abort` |
| A bisect | `git bisect reset` |

### Git says I'm in a "detached HEAD" state

You're looking at a commit instead of a branch. Nothing is broken.

If you haven't made any commits here, run `git switch main` to leave. If you have, keep them by making a branch first:

```bash
git switch -c my-branch
```

### I'm stuck in a strange editor or a screen that won't let me type

| What you see | What to press |
|---|---|
| Vim, with `~` down the left side | Esc, then `:wq` and Enter to save, or `:q!` and Enter to leave without saving |
| A `:` or `(END)` at the bottom | `q` |
| Nano, with a menu at the bottom | Ctrl+X |

## Sort out problems with the server

### My push was rejected

Read the message, because each one needs a different answer:

| The message says | What to do |
|---|---|
| "fetch first" or "non-fast-forward" | Someone else pushed. Run `git pull --no-rebase --no-edit`, test, and push again. |
| "not allowed to push code to protected branches" | Push to a branch of your own, and open a merge request. |
| "already exists", about a tag | The server has a tag with that name. Use its version, or choose another name. |
| "not allowed to create this tag" | Ask a maintainer to create it. |

The [rejected push lab](../labs/rejected-push/README.md) lets you practice these.

### I committed a password or another secret

1. **Change the password now**, before you do anything in Git.
2. If you've pushed, tell your administrator. Assume that someone has seen it.
3. If you haven't pushed, and the secret is only in your last commit, remove it from the file. Then stage the file and run
   `git commit --amend --no-edit`.
4. If you haven't pushed, but the secret is in an older commit, **don't push**. Removing it from the file now leaves it in the history. Ask for help.
5. If it's already on the server, ask the project's owner to remove it. In GitLab, that's **Remove blobs** or **Redact text**, in **Settings > Repository >
   Repository maintenance**.

### My copy is such a mess that I want to start again

That's fine. Rename the folder instead of deleting it, and clone the project again. You can copy your files from the old folder when
you're ready.

## If you're still stuck

Stop typing commands, and ask someone. Copy the output of these three, because they'll want to see it:

```bash
git status
git log --oneline --graph --all -15
git reflog -15
```
