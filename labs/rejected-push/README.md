# Lab: rejected push

GitLab turns down pushes for several reasons, and each one needs a different response. In this lab,
you'll run into three of them in a row. None of them means that you've lost work, and none of them
needs `--force`.

The practice server copies GitLab's rules, so the messages look like the real ones.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start rejected-push
cd ~/railcar-labs/rejected-push/work
```

You've already made a commit that shortens the brake delay, and tagged it `v2.0`.

## 1. A protected branch

Run `git push`. The server turns it down:

```text
remote: GitLab: You are not allowed to push code to protected branches on this project.
```

You committed to `main`, which is protected so that every change gets reviewed first. You don't need
to redo your work. You only need to put it on a branch of its own:

1. Run `git switch -c faster-brakes`. This creates a branch that includes your commit, and moves you to
   it.
2. Run `git push -u origin faster-brakes`. The `-u` links your branch to the server's, so that later you
   can run `git push` by itself.

## 2. A branch with someone else's commits

That push was turned down too, but for a different reason:

```text
! [rejected]        faster-brakes -> faster-brakes (fetch first)
```

Dana already pushed a commit to a branch with the same name, and you don't have it. Forcing your push
would erase Dana's work. Combine the two instead:

1. Run `git pull --no-rebase --no-edit origin faster-brakes`.
2. In a real project, build and run the tests now, because nobody has tried both changes together.
3. Run `git push -u origin faster-brakes` again. This time, the server accepts it.

## 3. A protected tag

Run `git push origin v2.0`:

```text
remote: GitLab: You are not allowed to create this tag as it is protected.
```

Release tags are protected so that a release happens only when the team means it to. There's nothing to
fix here. Ask a maintainer to create the tag, and delete yours with `git tag -d v2.0` so that it doesn't
clash with theirs later.

## Tidy up

Your own `main` still has the commit that the server turned down. Put it back to match the server:

```bash
git branch --force main origin/main
```

This moves only your copy of `main`. Your work is safe on `faster-brakes`, where your next step in GitLab
would be to open a merge request.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check rejected-push
```

To start over, run `./labs/lab reset rejected-push`. This deletes your work in the lab.
