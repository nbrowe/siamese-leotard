# Lab: tag clash

You're about to release version 1.0, so you tagged your latest commit `v1.0`. Meanwhile, your
coworker Dana found a mistake, fixed it, and released the fixed version as `v1.0` too. Now the
same name means two different things.

In this lab, you'll see how Git reports the clash, and learn which tag to keep.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start tag-clash
cd ~/railcar-labs/tag-clash/work
```

## See the problem

1. Run `git fetch --tags` to get the server's tags. Git refuses to replace yours:

   ```text
   ! [rejected]        v1.0       -> v1.0  (would clobber existing tag)
   ```

   "Clobber" means overwrite. You already have a `v1.0`, and Git won't change it without being
   told to.

2. Try sending your tag instead, with `git push origin v1.0`. The server refuses too:

   ```text
   ! [rejected]        v1.0 -> v1.0 (already exists)
   ```

3. Run `git fetch` to get Dana's commit, then `git log --oneline --graph --all` to see both. Your `v1.0` tag is on "Prepare
   release", but Dana released "Fix top speed".

## Decide which tag to keep

Keep the server's tag. Your coworkers may have already built and tested from it, so changing it
would leave people with different versions of `v1.0`. That's why you shouldn't force your tag onto
the server, even if Git lets you.

1. Run `git tag -d v1.0` to delete your own tag. This removes only the name. Your commit is still
   there.
2. Run `git fetch --tags` again. This time, Git accepts the server's `v1.0`.
3. Run `git log --oneline --graph --all` again. The tag is now on "Fix top speed".

If you still need a tag for your own commit, give it a name that nobody has used.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check tag-clash
```

To start over, run `./labs/lab reset tag-clash`. This deletes your work in the lab.
