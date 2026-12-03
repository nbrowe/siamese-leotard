# Lab: upstream conflict

You and your coworker Dana are both working on a program that works out how much track a train needs to
stop. You made it allow for wet track. Dana made it allow for long trains, which need more room. You both
changed the same line, and Dana pushed first.

In this lab, you'll combine the two changes and prove that the result works. You need `gprbuild`.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start upstream-conflict
cd ~/railcar-labs/upstream-conflict/work
```

Your change is already committed. Run `git show` to read it, and `./test.sh` to see that it works.

## Find the conflict

1. Run `git push`. The server turns it down with "fetch first", because Dana's commit got there before
   yours.
2. Run `git pull --no-rebase --no-edit` to get Dana's commit. Git combines what it can, then stops:

   ```text
   Auto-merging src/braking.adb
   CONFLICT (content): Merge conflict in src/braking.adb
   Auto-merging tests/test_braking.adb
   Automatic merge failed; fix conflicts and then commit the result.
   ```

   Both tests were combined without any trouble. Only the calculation needs your help.

3. Open `src/braking.adb`. Git has marked the conflict. Your version is above the `=======` line, and
   Dana's is below it:

   ```text
   <<<<<<< HEAD
         return Speed * (if Wet then 3 else 2);
   =======
         return Speed * 2 + Cars * 5;
   >>>>>>> eb24d105af599d1c8d13a0a499a209fbe2c803a3
   ```

Before you edit anything, say what each line is trying to do. Yours uses a bigger number when the track is
wet. Dana's adds 5 meters for each car.

## Try the obvious answer

It's tempting to keep your own line, since you know it works. Try it, so you can see what happens:

1. Delete the three marker lines and Dana's line, then save the file.
2. Run `./test.sh`. It compiles, but Dana's test fails:

   ```text
   FAIL: long train: expected 40, but got 20
   pass: dry track
   pass: wet track
   ```

This is why you always run the tests before you commit a merge. Git can tell that you've removed the
markers, but it can't tell whether the code still does its job. Without the tests, you would've quietly
undone Dana's work.

## Combine both changes

1. Change the line so that it does both jobs:

   ```ada
         return Speed * (if Wet then 3 else 2) + Cars * 5;
   ```

2. Run `./test.sh` again. All three tests pass.
3. Run `git add src/braking.adb` to tell Git that the conflict is settled.
4. Run `git commit --no-edit` to finish the merge with Git's standard message.
5. Run `git push`.

If you get lost partway through, run `git merge --abort`. It takes you back to where you were before the
pull, so you can start again.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check upstream-conflict
```

The check builds a fresh copy of what's on the server and runs its tests.

To start over, run `./labs/lab reset upstream-conflict`. This deletes your work in the lab.
