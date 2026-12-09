# 1. Getting familiar with Git

If you've used IBM Rational Synergy for years, Git can feel backwards at first. You
already know the important part, though: you change files, keep a history of those
changes, and share them with your team. Git does the same job in a different order.

In this module, you'll follow one small change to one file, from the moment you edit it
until your team can get it. Then you'll do it yourself in the lab.

## What you'll learn

- How your copy of a project differs from the server's copy
- What happens when you change a file, and how to see exactly what changed
- How to save a change as a commit
- How to share your commits with your team

## New terms

You'll see these words throughout the course. You don't need to memorize them now, but you can
come back here whenever one is unclear.

| Term | What it means |
|---|---|
| Repository, or repo | A project and its full history |
| Clone | Your own copy of a repository, or the act of making one |
| Commit | A saved set of changes, with a message that explains them |
| Stage | To choose a change for your next commit |
| Index | Where Git keeps your staged changes until you commit them. It's also called the staging area. |
| Branch | A named line of commits. Most projects call their shared branch `main`. |
| Push | To send your commits to the server |
| Pull | To get new commits from the server and combine them with yours |
| Merge | To combine two lines of work into one |
| `origin` | Git's default name for the server you cloned from |

## Git concepts

Compared to Synergy, Git works on the following principles:

### You have your own copy of everything

In Synergy, the project lives in a shared database. You check a file out, change it, and
check it back in. Once it's checked in, everyone else can get your change.

In Git, you start by **cloning** the project. This copies the whole project to your
computer, including its full history. The server has a copy, you have a copy, and so does
each of your coworkers.

Your copy is yours to experiment with. If you break the build or delete the wrong file,
nobody else is affected, because nothing leaves your computer until you send it.

### You don't check files out

This is the habit that takes the longest to change. In Synergy, you check a file out before you can
change it. In Git, there's no such step. You open the file, change it, and save it, and Git notices the
change by itself.

As in Synergy, two people can work on the same file at the same time. Synergy calls the results parallel
versions. Git combines them when you merge, and it asks for help if both people changed the same lines.
Module 2 covers that.

**Be careful with `git checkout`.** It sounds like Synergy's check-out, but it does
something very different. Running `git checkout pump.adb` throws away any edits to that file
that you haven't staged, and Git doesn't ask first.

### A change moves through four places

Saving a file in your editor is only the first step. From there, you decide when the change
moves forward:

| Place | What it holds | How a change gets there |
|---|---|---|
| Your files | The files you edit | You save the file in your editor |
| Index (staged) | Changes you've chosen for your next commit | `git add` |
| Your repo | Commits saved on your computer | `git commit` |
| Server | Commits your team can get | `git push` |

Select **Next** to watch one change move through all four places:

<!-- demo: edit-commit-push -->

The last two steps are the biggest difference from Synergy. Checking in a file shares it,
but **committing doesn't share anything**. Your team can't get your commits until you push
them.

## The commands

### Follow one change from start to finish

Imagine you've joined a team that maintains the software for a pump. You've cloned the
project, and it has one file, `pump.adb`:

```ada
with Ada.Text_IO;

procedure Pump is
   Max_Speed : constant Integer := 120;
begin
   Ada.Text_IO.Put_Line ("Maximum speed:" & Integer'Image (Max_Speed));
end Pump;
```

The pump overheats at 120, so you've been asked to lower its maximum speed to 100.

#### 1. Change the file

Open `pump.adb` in your editor, change `120` to `100`, and save the file. The line now looks
like this:

```ada
   Max_Speed : constant Integer := 100;
```

That's all it takes to start working. The file on your computer has changed, but Git hasn't
recorded anything yet.

#### 2. Ask Git what changed

Run `git status`. It's the most useful command in Git, because it tells you where you are
and what you can do next:

```text
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   pump.adb

no changes added to commit (use "git add" and/or "git commit -a")
```

Git noticed that you modified `pump.adb`. The name `origin` means the server you cloned
from, so `origin/main` is the server's `main` branch as of the last time you contacted it.

That names the file, but not what's different inside it. To see that, run `git diff`:

```diff
diff --git a/pump.adb b/pump.adb
index afbe439..80582ea 100644
--- a/pump.adb
+++ b/pump.adb
@@ -1,7 +1,7 @@
 with Ada.Text_IO;
 
 procedure Pump is
-   Max_Speed : constant Integer := 120;
+   Max_Speed : constant Integer := 100;
 begin
    Ada.Text_IO.Put_Line ("Maximum speed:" & Integer'Image (Max_Speed));
 end Pump;
```

You can skip the first five lines for now. In the rest, a line that starts with `-` is the
old version, and a line that starts with `+` is the new one. Lines without either haven't
changed, and are there to show you where you are in the file.

Get into the habit of reading the diff before every commit. It's the easiest way to catch a
typo or a leftover debugging line. This is also a good time to build the project and run its
tests.

#### 3. Choose what goes in the commit

Run `git add pump.adb`. This **stages** your change by copying it into the **index**, which is
where Git gathers everything for your next commit. People say "staged" and "in the index" to
mean the same thing.

Staging can seem like an extra step, but it lets you commit only part of your work. If you'd
also changed a second file and weren't finished with it, you could leave it out.

Run `git status` again, and the file has moved to a new list:

```text
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   pump.adb
```

If you edit the file again after staging it, run `git add` again too. Otherwise, the commit
won't include your newest edits.

#### 4. Save the commit

Run this command:

```bash
git commit -m "Limit pump speed"
```

Git saves the staged change in your repo, along with your name, the date, and the message.
Write the message for a coworker who'll read it a year from now and wonder why the file
changed.

Run `git status` once more:

```text
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

"Ahead by 1 commit" means you have a commit that the server doesn't. Your work is saved, but
only on your computer.

#### 5. Share it with your team

Run `git push`. Git sends your commit to the server, and your coworkers get it the next time
they pull. If you run `git status` now, it says that your branch is up to date again.

### When someone else pushed first

Sooner or later, a coworker will push a commit while you're working on yours. When you push,
the server rejects it, because accepting it would lose your coworker's commit. Nothing is
broken, and your work is safe.

First, get your coworker's commit and combine it with yours:

```bash
git pull --no-rebase --no-edit
```

The two options tell Git to join both sets of work with a merge, and to use its standard
message for the merge instead of opening an editor. When only your coworker has new commits,
plain `git pull` is enough.

Next, **build the project and run its tests again**. Your change worked by itself, and so did
your coworker's, but nobody has tried them together until now. If the tests pass, run
`git push` again.

<!-- demo: sharing-a-server -->

### Command reference

| Command | What it does |
|---|---|
| `git clone <address>` | Copies a project from the server to your computer |
| `git status` | Shows what you've changed and what's staged |
| `git diff` | Shows changes you haven't staged, line by line |
| `git add <file>` | Stages a file by copying its changes into the index |
| `git commit -m "<message>"` | Saves the staged changes as a commit |
| `git log --oneline` | Lists commits, newest first |
| `git push` | Sends your commits to the server |
| `git pull` | Gets new commits from the server and merges them into yours |

## The same steps in VS Code

VS Code runs the same Git commands for you, so you can switch between it and the terminal at
any time.

1. Open the project folder, change a file, and save it.
2. Select **Source Control** on the left. Your file is listed under **Changes**.
3. Select the file to see the old and new versions side by side. This is the same information
   as `git diff`.
4. Select **+** beside the file to stage it. It moves to **Staged Changes**.
5. Type a message in the box at the top and select **Commit**.
6. Select **Sync Changes** to send your commit to the server.

**Sync Changes** pulls before it pushes, so it can send combined code that you haven't
tested. If a coworker may have pushed, use the commands above instead.

## Common mistakes

| What happened | What to do |
|---|---|
| Your team can't see your change | You probably committed it but didn't push it. Run `git status`. If it says your branch is ahead, run `git push`. |
| Your commit is missing a file | The file wasn't staged. Run `git add` on it, then make another commit. |
| You ran `git checkout` on a file and your edits disappeared | Git can't bring back edits that were never staged or committed. If the file is still open in your editor, try its undo command. |
| `git diff` or `git log` filled the screen and won't let you type | Git is showing you one page at a time. Press the space bar for the next page, or `q` to leave. |
| `git commit` opened an editor you don't know | You left out `-m`. In Vim, press Esc, type `:q!`, and press Enter to cancel. Then run the command again with `-m` and a message. |
| The server rejected your push | Someone else pushed first. Run `git pull --no-rebase --no-edit`, run your tests, and push again. Don't use `--force`, because it can erase your coworker's commits. |

## The lab

Now it's your turn. In [the first-push lab](../labs/first-push/README.md), you'll change a
file, look at the difference, commit it, and push it to a practice server. The server is only
a folder on your computer, so there's nothing you can break.

## Check yourself

Choose an answer for each question, then select **Show the answers** to check.

1. You've just run `git commit`. When can your team get your change?

    - A. Now, the same as a check-in in Synergy
    - B. After you run `git push`
    - C. After a build manager approves it

2. What do you need to do before you edit a file?

    - A. Run `git checkout` on it
    - B. Lock it on the server
    - C. Nothing. Open it, change it, and save it.

3. You've changed two files, but you've finished only one of them. How do you commit only the finished one?

    - A. Run `git add` on the finished file, then commit
    - B. Undo the changes to the other file first
    - C. Commit both, and fix the unfinished one later

4. The server rejects your push because a coworker pushed first. What do you do?

    - A. Run `git push --force`
    - B. Delete your clone and start over
    - C. Pull, run the tests, and push again

<details>
<summary>Show the answers</summary>

1. **B.** Committing saves your change only on your computer. Pushing shares it.
2. **C.** Git notices changes by itself. Be careful, because `git checkout` on a file throws away your edits.
3. **A.** Only staged changes go into a commit, so the unfinished file stays out.
4. **C.** Pulling combines your work with your coworker's. `--force` could erase their commit.

</details>

## Recap

You followed one change from your editor to your team, then made one yourself:

- **Your copy is separate from the server's.** You edited files without checking them out or
  affecting anyone else.
- **Git shows you what changed.** `git status` lists the files, and `git diff` shows the lines.
- **Committing saves your work on your computer.** You chose the changes with `git add`, then
  saved them with `git commit`.
- **Pushing shares your work.** In the lab, the server didn't have your change until you ran
  `git push`.

If you remember only one thing, remember to run `git status` whenever you're unsure. It never
changes your files, and it usually suggests what to do next.
