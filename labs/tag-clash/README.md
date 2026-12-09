# Lab: tag clash

You're about to release version 1.0, so you tagged your latest commit `v1.0`. Meanwhile, your
coworker Dana found a mistake, fixed it, and released the fixed version as `v1.0` too. Now the
same name means two different things.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start tag-clash
cd ~/railcar-labs/tag-clash/work
```

## Your goal

Make your `v1.0` tag point to the same commit as the server's, without changing the server's tag.

Try it without help first. Module 2 covers tags. If you get stuck, open one hint at a time.

<details>
<summary>Hint 1: Where do I start?</summary>

Try to get the server's tags, and then try to send yours. Read what Git says each time. "Clobber" means overwrite.

</details>

<details>
<summary>Hint 2: Which tag is the real one?</summary>

Run `git fetch`, then `git log --oneline --graph --all` to see your commit and Dana's side by side. Which `v1.0` have your
coworkers already built and tested from?

</details>

<details>
<summary>Hint 3: Git still won't take the server's tag.</summary>

Git won't replace a tag that you already have. Deleting a tag removes only its name, not the commit it points to.

</details>

<details>
<summary>Show the steps</summary>

1. Run `git fetch --tags`. Git refuses, because it "would clobber existing tag".
2. Run `git push origin v1.0`. The server refuses too, because its `v1.0` "already exists".
3. Run `git fetch`, then `git log --oneline --graph --all`. Your `v1.0` is on "Prepare release", but Dana released "Fix top
   speed".
4. Run `git tag -d v1.0` to delete your own tag. Your commit is still there.
5. Run `git fetch --tags` again. This time, Git accepts the server's `v1.0`.
6. Run `git log --oneline --graph --all` again. The tag is now on "Fix top speed".

</details>

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check tag-clash
```

To start over, run `./labs/lab reset tag-clash`. This deletes your work in the lab.

## Why the server's tag wins

Your coworkers may have already built and tested from the server's `v1.0`. If you changed it, people would have different
versions of `v1.0`, and nobody could be sure which one was released. That's why you shouldn't force your tag onto the server,
even if Git lets you.

If you still need a tag for your own commit, give it a name that nobody has used.
