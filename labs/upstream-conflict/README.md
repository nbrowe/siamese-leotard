# Lab: upstream conflict

You and your coworker Dana are both working on a program that works out how much track a train needs to
stop. You've started making it allow for wet track. Dana made it allow for long trains, which need more
room. You both changed the same line, and Dana has already pushed hers to `main`.

You need `gprbuild` for this lab.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start upstream-conflict
cd ~/railcar-labs/upstream-conflict/work
```

Your change is finished but not committed yet, and you're still on `main`. Run `git status` and `git diff` to see it, and
`./test.sh` to see that it works.

## Your goal

Put your change on a branch called `wet-track`, and push that branch to the server. Before you push, combine it with Dana's
latest work from `main`, so that the code on your branch passes all of its tests. Don't push to `main`. On a real project, a
merge request would bring your branch into `main` after someone reviewed it.

Try it without help first. Module 2 follows the same steps with `pump.adb`. If you get stuck, open one hint at a time.

If you get lost partway through a merge, `git merge --abort` takes you back to where you started.

<details>
<summary>Hint 1: How do I get my change onto a branch?</summary>

Creating a branch brings your uncommitted changes with it. Create the branch, then commit on it.

</details>

<details>
<summary>Hint 2: How do I get Dana's work?</summary>

Your copy doesn't know about Dana's commit until you ask the server. Get the server's latest commits, then merge the server's
`main` into your branch.

</details>

<details>
<summary>Hint 3: Git says there's a conflict. Now what?</summary>

Open the file that Git names. Before you change anything, say out loud what your line does, and what Dana's line does.
The right answer might not be either one.

</details>

<details>
<summary>Hint 4: It compiles, but a test fails.</summary>

Read the name of the test that fails. Whose change does it check? Something from that person's line is missing from
yours.

</details>

<details>
<summary>Show the steps</summary>

1. Run `git switch -c wet-track`. Your uncommitted change comes with you to the new branch.
2. Run `git commit -a -m "Allow for wet track"`. The `-a` stages every changed file that Git already knows about.
3. Run `git fetch`, then `git merge --no-edit origin/main`. Git combines the tests by itself, but stops at a conflict in
   `src/braking.adb`.
4. Open `src/braking.adb`. Your line is above `=======`, and Dana's is below it.

```text
<<<<<<< HEAD
      return Speed * (if Wet then 3 else 2);
=======
      return Speed * 2 + Cars * 5;
>>>>>>> origin/main
```

Yours uses a bigger number on wet track. Dana's adds 5 meters for each car. Replace all five lines with one that does
both:

```ada
      return Speed * (if Wet then 3 else 2) + Cars * 5;
```

5. Run `./test.sh`. All three tests pass.
6. Run `git add src/braking.adb`, then `git commit --no-edit`.
7. Run `git log --oneline --graph --all`. Your branch and `main` split apart, then join again at the merge.
8. Run `git push -u origin wet-track`.

</details>

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check upstream-conflict
```

The check builds a fresh copy of your branch from the server and runs its tests. If it says "Not yet", it tells you what's
missing.

To start over, run `./labs/lab reset upstream-conflict`. This deletes your work in the lab.

## Why it mattered

**The branch kept `main` safe.** Everything you tried, including any wrong answers, happened on `wet-track`. Nobody who pulled
`main` in the meantime got half-finished code.

**The tests caught what Git couldn't.** Many people keep their own line at first, because they know it works. It compiles,
and Git is satisfied once the markers are gone, but Dana's long-train test fails:

```text
FAIL: long train: expected 40, but got 20
```

Without the tests, you would've quietly undone Dana's work, and nobody would've noticed until a long train needed to stop.
