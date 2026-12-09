# Lab: bisect

Version 1.0 of the train program passed its tests. Today, one fails. There have been 15 commits since then, and
none of their messages mentions a problem.

You could read all 15. Or you could let Git help: test a commit in the middle, see which half the problem is in, and
repeat. That's called a **bisect**, and it finds one bad commit out of 15 in about four tests. You need `gprbuild`.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start bisect
cd ~/railcar-labs/bisect/work
```

Run `./test.sh` to see the problem:

```text
FAIL: dry track: expected 20, but got 21
```

## Your goal

Find the commit that broke the test, and tag it `first-bad`. Then finish the bisect, so that you're back where you started.

Try it without help first. [Advanced Git](../../course/advanced-git.md#find-the-commit-that-broke-something) has the commands.
Do it by hand once, testing each commit yourself, before you let Git run the tests for you. If you get stuck, open one hint at a
time.

<details>
<summary>Hint 1: Where do I start?</summary>

A bisect needs one commit that has the problem and one that doesn't. You're on a bad one now. Which version did the tests last
pass on?

</details>

<details>
<summary>Hint 2: Git moved me to another commit. Now what?</summary>

Run the tests, then tell Git whether this commit is good or bad. Keep going until Git says "is the first bad commit". Does that
commit's change explain the failing test?

</details>

<details>
<summary>Hint 3: How do I tag the commit Git found?</summary>

Tag it before you finish the bisect. You can use the ID that Git printed, or `refs/bisect/bad`, which is Git's name for the
commit it found.

</details>

<details>
<summary>Show the steps</summary>

By hand:

1. Run `git bisect start`.
2. Run `git bisect bad`. This tells Git that the commit you're on has the problem.
3. Run `git bisect good v1.0`. This tells Git that version 1.0 didn't. Git moves you to a commit in the middle.
4. Run `./test.sh`. If it passes, run `git bisect good`. If it fails, run `git bisect bad`. Git moves you to another commit each
   time.
5. Repeat step 4 until Git says "is the first bad commit".
6. Run `git bisect reset` to go back to where you started.

Then let Git run the tests for you, and tag what it finds:

```bash
git bisect start HEAD v1.0
git bisect run ./test.sh
git tag first-bad refs/bisect/bad
git bisect reset
```

</details>

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check bisect
```

To start over, run `./labs/lab reset bisect`. This deletes your work in the lab.

## Why this works

Each test rules out half of the commits that are left, so 15 commits take about four tests, and a thousand take about ten.
`git bisect run` works with any command that succeeds on a good commit and fails on a bad one.

Now that you know exactly which change caused the problem, fixing it is usually the easy part. Bisect works best when every
commit builds, which is another reason to make small commits that work.
