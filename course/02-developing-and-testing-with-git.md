# 2. Developing and testing with Git

In Module 1, you made one change and sent it straight to the server. Real work is messier. You'll have
something half finished when an urgent problem comes in, and your coworkers will change the same files
you do.

This module shows you how to keep your work separate until it's ready, combine it with everyone else's,
and make sure the result still works.

## What you'll learn

- How to work on a branch, so unfinished work doesn't affect anyone
- How to combine your work with your team's
- How to resolve a conflict, and why you test before you commit the result
- How to name a release with a tag
- How to set unfinished work aside and come back to it

## New terms

| Term | What it means |
|---|---|
| `HEAD` | Git's name for where you are now, which is usually the latest commit on your branch |
| Conflict | Two changes to the same lines, which Git needs you to combine |
| Conflict markers | Lines that Git adds to a file to show where a conflict is |
| Fetch | To get new commits from the server without changing your files |
| Rebase | To move your commits so that they start from a newer point |
| Tag | A permanent name for one commit, usually a release |
| Stash | To set unfinished changes aside, or the place where Git keeps them |

## Git concepts

### A branch keeps your work separate

A **branch** is a line of commits with its own name. When you create one, you get a private place to work
that starts from where you are now. You can commit as often as you like, and `main` doesn't change.

Branches cost almost nothing, so make one for every task, even a small one. When the work is ready, it
joins `main`. When an idea doesn't work out, you can leave the branch behind.

<!-- demo: branch-and-merge -->

### A conflict is a question, not an error

When you merge, Git combines both sets of changes by itself if they're in different places. If you and a
coworker changed the same lines, Git can't know which version is right, so it stops and asks you. That's
a conflict.

The answer often isn't "mine" or "theirs". Both of you had a reason for your change, so the right answer is
usually a third version that does what you both wanted.

**Always build and test before you commit the result.** Git can tell whether you've settled the conflict, but
it can't tell whether the code works.

<!-- demo: resolve-and-test -->

### Merging and rebasing both combine work

A **merge** keeps both lines of work and adds a commit that joins them. A **rebase** takes your commits and
replays them on top of the newer work, so the history looks like one straight line.

<!-- demo: rebase -->

Rebasing replaces your commits with new copies. That's fine while they're only on your computer. Once you've
pushed them, other people may be using the originals, so **rebase only commits that you haven't pushed**. If
you aren't sure, merge. It's always safe.

### A tag names a release

A branch moves forward each time you commit. A **tag** stays where you put it, so it's the right way to mark
exactly what you released. Years later, you can still get the same code back.

This works only if everyone agrees on what each tag means. If your tag and the server's have the same name but
point to different commits, keep the server's.

<!-- demo: clashing-tags -->

## The commands

### Follow one branch from start to finish

You're still working on the pump from Module 1. Operators have asked for the units to be shown next to the speed.
This is `pump.adb` now:

```ada
with Ada.Text_IO;

procedure Pump is
   Max_Speed : constant Integer := 100;
begin
   Ada.Text_IO.Put_Line ("Maximum speed:" & Integer'Image (Max_Speed));
end Pump;
```

#### 1. Create a branch

Run `git switch -c show-units`. The `-c` stands for create. Git makes the branch and moves you to it:

```text
Switched to a new branch 'show-units'
```

Your files look the same, because the branch starts from where you were.

#### 2. Change the file and commit it

Add the units to the message and save the file:

```ada
   Ada.Text_IO.Put_Line ("Maximum speed:" & Integer'Image (Max_Speed) & " rpm");
```

Then stage and commit it, as you did in Module 1:

```bash
git add pump.adb
git commit -m "Show units"
```

The commit is on `show-units`, and `main` hasn't changed. To see for yourself, run `git switch main` and open the
file. The units are gone. Run `git switch show-units`, and they're back. Git changes the files in your folder to
match the branch you're on.

#### 3. Get your team's latest work

While you were working, your coworker Dana shortened the same message from "Maximum speed" to "Top speed", and that
change is now on `main`. Before you share your branch, combine it with the latest `main`:

```bash
git fetch
git merge --no-edit origin/main
```

`git fetch` gets Dana's commit from the server, and `git merge` combines it with your branch. You both changed the same
line, so Git stops:

```text
Auto-merging pump.adb
CONFLICT (content): Merge conflict in pump.adb
Automatic merge failed; fix conflicts and then commit the result.
```

#### 4. Resolve the conflict

Open `pump.adb`. Git has put both versions in the file, with markers around them:

```text
<<<<<<< HEAD
   Ada.Text_IO.Put_Line ("Maximum speed:" & Integer'Image (Max_Speed) & " rpm");
=======
   Ada.Text_IO.Put_Line ("Top speed:" & Integer'Image (Max_Speed));
>>>>>>> origin/main
```

The part above `=======` is yours, because `HEAD` is where you are. The part below it came from `main`.

Ask yourself what each person wanted. You wanted the units, and Dana wanted a shorter message. Replace all five lines
with one that does both:

```ada
   Ada.Text_IO.Put_Line ("Top speed:" & Integer'Image (Max_Speed) & " rpm");
```

#### 5. Build and test, then commit

Don't commit yet. Build the program and run it, along with any tests your project has:

```bash
gprbuild -q pump.adb
./pump
```

```text
Top speed: 100 rpm
```

Both changes are there, so you can finish the merge:

```bash
git add pump.adb
git commit --no-edit
```

`git add` tells Git that the conflict is settled. `--no-edit` uses Git's standard message for the merge.

If you get lost partway through a merge, run `git merge --abort`. It takes you back to where you were before you
started.

#### 6. Share your branch

Run `git push -u origin show-units`. The server doesn't have this branch yet, so you give its name the first time. The
`-u` links the two, and after that you can run `git push` by itself.

Your work is on the server now, but it isn't part of `main`. Module 4 shows you how to ask for that with a merge
request.

### Set unfinished work aside

You're halfway through a change when someone needs a quick fix. You aren't ready to commit, but you need a clean copy
to work from. Run `git stash`, and Git puts your changes away and restores your files to the last commit.

Next, start the fix from the latest `main`, so that your unfinished commits don't come along:

```bash
git switch main
git pull
git switch -c urgent-fix
```

When you're done, go back to the branch you were on and run `git stash pop` to bring
your changes back. A stash is easy to forget, so use it for minutes or hours, and commit anything you need to keep for
longer. New files aren't included unless you run `git stash -u`.

### Tag a release

To mark the latest commit as version 1.0 and send the tag to the server:

```bash
git tag -a v1.0 -m "First release"
git push origin v1.0
```

Tags aren't included when you run `git push` by itself, so you push them by name. Many projects let only certain people
create release tags. Module 4 covers what happens if you aren't one of them.

### Command reference

| Command | What it does |
|---|---|
| `git switch -c <branch>` | Creates a branch and moves you to it |
| `git switch <branch>` | Moves you to another branch |
| `git branch` | Lists your branches, with a `*` beside the one you're on |
| `git fetch` | Gets new commits from the server without changing your files |
| `git merge --no-edit origin/main` | Combines the latest `main` with your branch |
| `git merge --abort` | Cancels a merge that you haven't committed |
| `git rebase origin/main` | Replays your unpushed commits on top of the latest `main` |
| `git stash` and `git stash pop` | Sets changes aside, and brings them back |
| `git tag -a <name> -m "<message>"` | Names the latest commit |
| `git fetch --tags` | Gets the server's tags |
| `git reflog` | Lists where you've been, so you can find lost commits |

## The same steps in VS Code

1. Select the branch name in the bottom left corner, then **Create new branch**.
2. Change your files and commit them, as you did in Module 1.
3. To combine your branch with `main`, use the two commands from step 3 above in the VS Code terminal.
4. If there's a conflict, the file is listed under **Merge Changes**. Select it, then select **Resolve in Merge Editor**
   to see both versions side by side with the result below.
5. Build and run your tests in the terminal. **Complete Merge** only settles the conflict in the file. It doesn't check
   that the code works.
6. Select **Commit**, then **Publish Branch** to share your branch.

The conflicting lines also have links such as **Accept Current Change** and **Accept Both Changes**. They're quick, but
they can't write the third version for you. In the example above, every one of them gives the wrong answer.

## Common mistakes

| What happened | What to do |
|---|---|
| You committed to `main` instead of a branch | If you haven't pushed, run `git switch -c <branch>` to take the commit with you. Then run `git branch --force main origin/main` to put `main` back. |
| You committed a file that still has conflict markers | Edit the file to remove them, test it, and make another commit. Searching for `<<<<<<<` finds any that are left. |
| You kept one side of a conflict and a test fails | You probably removed something the other person needed. Read their commit with `git log -p`, then write a version that does both. |
| You committed files that the build created | Add their names to a file called `.gitignore`, so that Git stops offering them. Then run `git rm --cached <file>` for each one, or `git rm -r --cached <folder>` for a folder, and commit. |
| You can't switch branches because your changes would be overwritten | Commit your changes or stash them first. |
| `git fetch --tags` says it "would clobber existing tag" | Your tag and the server's are different. Run `git tag -d <name>`, then `git fetch --tags` to get the server's. |
| You lost a commit | Run `git reflog` to find it, then `git branch <name> <commit>` to bring it back. |
| `git pull` printed a long warning about "divergent branches" | You and a coworker may both have new commits. Run `git pull --no-rebase --no-edit` instead, which works on every version of Git. |

## The lab

This module has three labs. Each one sets up a small disaster on your computer for you to fix:

1. In [upstream conflict](../labs/upstream-conflict/README.md), you and Dana change the same calculation. You'll follow
   one branch from start to finish, and see an answer that compiles and is still wrong.
2. In [tag clash](../labs/tag-clash/README.md), you and Dana use the same tag for different versions.
3. In [lost work](../labs/lost-work/README.md), a commit disappears, and you get it back.

## Check yourself

Choose an answer for each question, then select **Show the answers** to check.

1. You added units to a message, and Dana shortened the same message. Git reports a conflict. What's the right result?

    - A. Your version, because you're the one merging
    - B. Dana's version, because it's already on `main`
    - C. A new version that has the units and the shorter message

2. You've removed the conflict markers, and the file looks right. What do you do before you commit?

    - A. Build the program and run the tests
    - B. Nothing. Git has checked that the merge worked.
    - C. Push it, so the pipeline can check it

3. You pushed your branch yesterday, and now you want the newest work from `main`. Which should you use?

    - A. `git rebase origin/main`
    - B. `git merge origin/main`
    - C. Either one. They do the same thing.

4. Your tag `v1.0` and the server's `v1.0` point to different commits. What do you do?

    - A. Delete yours and fetch the server's
    - B. Push yours with `--force`
    - C. Ask everyone else to delete theirs

<details>
<summary>Show the answers</summary>

1. **C.** Both of you had a reason for your change. Keeping only one side undoes the other person's work.
2. **A.** Git can tell that you settled the conflict, but not that the code works.
3. **B.** Rebasing replaces commits with new copies, so rebase only commits that you haven't pushed.
4. **A.** The server's tags are the real ones, because everyone else uses them.

</details>

## Recap

- **A branch keeps your work separate.** You can commit freely without affecting `main`.
- **A conflict is a question about what both people wanted.** In the lab, keeping only one side undid someone's work.
- **Test before you commit a merge.** The compiler was happy with the wrong answer, and only the tests caught it.
- **Merge when you're unsure.** Rebase only commits that you haven't pushed.
- **The server's tags are the real ones.** Replace yours, not theirs.
- **Committed work is hard to lose.** `git reflog` can find it, even after a reset.

If you remember only one thing, remember to run the tests before you commit a merge.
