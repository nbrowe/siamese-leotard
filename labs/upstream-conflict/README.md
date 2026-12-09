# Lab: upstream conflict

You and your coworker Dana are both working on a program that works out how much track a train needs to
stop. You made it allow for wet track. Dana made it allow for long trains, which need more room. You both
changed the same line, and Dana pushed first.

You need `gprbuild` for this lab.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start upstream-conflict
cd ~/railcar-labs/upstream-conflict/work
```

Your change is already committed. Run `git show` to read it, and `./test.sh` to see that it works.

## Your goal

Get your commit onto the server without losing Dana's, so that the code on the server passes all of its tests.

Try it without help first. Module 2 has every command you need. If you get stuck, open one hint at a time.

If you get lost partway through a merge, `git merge --abort` takes you back to where you started.

<details>
<summary>Hint 1: Where do I start?</summary>

Run `git push` and read what the server says. Then do what Module 1 says to do when someone else pushed first.

</details>

<details>
<summary>Hint 2: Git says there's a conflict. Now what?</summary>

Open the file that Git names. Before you change anything, say out loud what your line does, and what Dana's line does.
The right answer might not be either one.

</details>

<details>
<summary>Hint 3: It compiles, but a test fails.</summary>

Read the name of the test that fails. Whose change does it check? Something from that person's line is missing from
yours.

</details>

<details>
<summary>Show the steps</summary>

1. Run `git push`. The server turns it down with "fetch first", because Dana's commit got there before yours.
2. Run `git pull --no-rebase --no-edit`. Git combines the tests by itself, but stops at a conflict in
   `src/braking.adb`.
3. Open `src/braking.adb`. Your line is above `=======`, and Dana's is below it.

```text
<<<<<<< HEAD
      return Speed * (if Wet then 3 else 2);
=======
      return Speed * 2 + Cars * 5;
>>>>>>> eb24d105af599d1c8d13a0a499a209fbe2c803a3
```

Yours uses a bigger number on wet track. Dana's adds 5 meters for each car. Replace all five lines with one that does
both:

```ada
      return Speed * (if Wet then 3 else 2) + Cars * 5;
```

4. Run `./test.sh`. All three tests pass.
5. Run `git add src/braking.adb`, then `git commit --no-edit`, then `git push`.

</details>

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check upstream-conflict
```

The check builds a fresh copy of what's on the server and runs its tests. If it says "Not yet", it tells you what's
missing.

To start over, run `./labs/lab reset upstream-conflict`. This deletes your work in the lab.

## Why the tests mattered

Many people keep their own line at first, because they know it works. It compiles, and Git is satisfied once the
markers are gone, but Dana's long-train test fails:

```text
FAIL: long train: expected 40, but got 20
```

Without the tests, you would've quietly undone Dana's work, and nobody would've noticed until a long train needed
to stop. Git can tell that you settled a conflict, but only the tests can tell that the code still does its job.
