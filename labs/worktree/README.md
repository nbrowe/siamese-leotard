# Lab: worktrees

You're halfway through a new timetable when someone calls. A red signal is lasting 3 seconds instead of 30, and it needs fixing now.

You could stash your work, as you learned in Module 2. But if your project takes an hour to build, or you have a dozen files open, it's
nicer to leave everything exactly as it is. A **worktree** is a second folder for the same repository, with a different branch in it.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start worktree
cd ~/railcar-labs/worktree/work
```

## Make the fix in a second folder

1. Run `git status`. You have an unfinished change to `timetable.txt`. Leave it alone.
2. Create a second folder with its own branch, starting from the server's `main`:

   ```bash
   git worktree add -b urgent-fix ../urgent-fix origin/main
   ```

3. Run `cd ../urgent-fix`. The unfinished timetable isn't here, because this folder has its own files.
4. Open `signals.txt`, change `3 seconds` to `30 seconds`, and save it.
5. Run `git commit -a -m "Fix the red signal time"`. The `-a` stages every changed file that Git already knows about.
6. Run `git push -u origin urgent-fix`.

## Go back to what you were doing

1. Run `cd ../work`, then `git status`. Your timetable is just as you left it.
2. Run `git worktree list` to see both folders.
3. Run `git worktree remove ../urgent-fix` to delete the second one. The branch and its commit are safe.

Two folders can't have the same branch at the same time. If Git says that a branch is "already checked out" or "already used by worktree",
look for it in `git worktree list`.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check worktree
```

To start over, run `./labs/lab reset worktree`. This deletes your work in the lab.
