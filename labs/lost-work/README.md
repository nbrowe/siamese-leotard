# Lab: lost work

You committed a timetable this morning. Then you ran `git reset --hard HEAD~1` to undo something
else, and the timetable disappeared. It happens to everyone at least once.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start lost-work
cd ~/railcar-labs/lost-work/work
```

Run `ls` and `git log --oneline`. There's no `timetable.txt`, and no "Add timetable" commit.

## Your goal

Get the "Add timetable" commit back onto a branch, so it has a name again and `timetable.txt` is back in your folder.

Try it without help first. Module 2 covers this. If you get stuck, open one hint at a time.

<details>
<summary>Hint 1: Where do I start?</summary>

`git log` shows only commits that a branch leads to. Git has another list that records everywhere your copy has been. Module 2's
command reference names it.

</details>

<details>
<summary>Hint 2: How do I read that list?</summary>

The newest entry is at the top. Look for the line that says "commit: Add timetable". The ID at the start of that line is your lost
commit.

</details>

<details>
<summary>Hint 3: I've found the commit. How do I keep it?</summary>

A commit that no branch leads to is easy to lose again. Create a branch at that commit, then merge it into `main`.

</details>

<details>
<summary>Show the steps</summary>

1. Run `git reflog`. It lists everywhere your copy has been, newest first. Your IDs will be different:

```text
e92f2de HEAD@{0}: reset: moving to HEAD~1
b40c926 HEAD@{1}: commit: Add timetable
e92f2de HEAD@{2}: commit (initial): Add signal times
```

`HEAD@{1}` is where you were one step ago, just before the reset.

2. Run `git branch found-it "HEAD@{1}"`. This creates a branch called `found-it` at the lost commit.
3. Run `git log --oneline found-it` to confirm that "Add timetable" is there.
4. Run `git merge found-it` to bring the timetable back to `main`.
5. Run `ls` again. `timetable.txt` is back.

</details>

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check lost-work
```

To start over, run `./labs/lab reset lost-work`. This deletes your work in the lab.

## What Git can and can't recover

Git keeps lost commits for a few weeks, so committing often is the best protection you have. It
can't recover edits that you never staged or committed, because it never had a copy of them.
