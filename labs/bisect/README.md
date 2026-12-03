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

## Find it by hand

1. Run `git bisect start`.
2. Run `git bisect bad`. This tells Git that the commit you're on has the problem.
3. Run `git bisect good v1.0`. This tells Git that version 1.0 didn't. Git moves you to a commit in the middle:

   ```text
   Bisecting: 7 revisions left to test after this (roughly 3 steps)
   ```

4. Run `./test.sh`. If it passes, run `git bisect good`. If it fails, run `git bisect bad`. Git moves you to another
   commit each time.
5. Repeat step 4 until Git says "is the first bad commit". Read the commit it names. Does the change explain the failing
   test?
6. Run `git bisect reset` to go back to where you started.

## Let Git do it

If a command can tell good from bad, Git can run the whole search for you:

```bash
git bisect start HEAD v1.0
git bisect run ./test.sh
```

The first line gives the bad commit and then the good one. Git runs `./test.sh` on each commit it picks, and stops when it
finds the first one that fails.

Before you finish, tag the commit that Git found, then go back to where you started:

```bash
git tag first-bad refs/bisect/bad
git bisect reset
```

`refs/bisect/bad` is Git's name for the commit it found. Now that you know exactly which change caused the problem, fixing it
is usually the easy part.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check bisect
```

To start over, run `./labs/lab reset bisect`. This deletes your work in the lab.
