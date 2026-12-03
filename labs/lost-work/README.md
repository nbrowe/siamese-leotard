# Lab: lost work

You committed a timetable this morning. Then you ran `git reset --hard HEAD~1` to undo something
else, and the timetable disappeared. It happens to everyone at least once.

In this lab, you'll get the commit back.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start lost-work
cd ~/railcar-labs/lost-work/work
```

## Find the lost commit

1. Run `ls`. There's a `signals.txt`, but no `timetable.txt`.
2. Run `git log --oneline`. The "Add timetable" commit is missing here too.
3. Run `git reflog`. This is Git's private diary of everywhere your copy has been, including places
   that no branch leads to anymore:

   ```text
   e92f2de HEAD@{0}: reset: moving to HEAD~1
   b40c926 HEAD@{1}: commit: Add timetable
   e92f2de HEAD@{2}: commit (initial): Add signal times
   ```

   The newest entry is at the top. `HEAD@{0}` is where you are now, and `HEAD@{1}` is where you were
   one step ago, just before the reset. Your commit IDs will be different.

## Bring it back

1. Run `git branch found-it "HEAD@{1}"`. This creates a branch called `found-it` at the lost commit,
   so it has a name again.
2. Run `git log --oneline found-it` to confirm that "Add timetable" is there.
3. Run `git merge found-it` to bring the timetable back to `main`.
4. Run `ls` again. `timetable.txt` is back.

## What Git can and can't recover

Git keeps lost commits for a few weeks, so committing often is the best protection you have. It
can't recover edits that you never staged or committed, because it never had a copy of them.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check lost-work
```

To start over, run `./labs/lab reset lost-work`. This deletes your work in the lab.
