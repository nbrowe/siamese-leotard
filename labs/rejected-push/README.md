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

You've already made a commit on `main` that shortens the brake delay, and tagged it `v2.0`.

## Your goal

1. Get your commit onto the server, on a branch called `faster-brakes`, without losing anyone else's work.
2. Try to push your `v2.0` tag, and decide what to do about it.
3. Leave your own `main` matching the server's.

Try it without help first. Read each message all the way through before you do anything, because each one tells you
something different. The common mistakes tables in Modules 2 and 4 cover the first two. If you get stuck, open the hint for
the message you're seeing.

<details>
<summary>Hint: "not allowed to push code to protected branches"</summary>

You committed to `main`, which only takes changes through merge requests. You don't need to redo your work. Put it on a branch
of its own, and push that branch instead.

</details>

<details>
<summary>Hint: "(fetch first)"</summary>

Someone already pushed to a branch with the same name, and you don't have their commit. Combine their work with yours, the same
way you do when someone pushes to `main` before you.

</details>

<details>
<summary>Hint: "not allowed to create this tag as it is protected"</summary>

There's nothing you can fix here. Who's allowed to create release tags? What should happen to your own copy of the tag, so it
doesn't clash with theirs later?

</details>

<details>
<summary>Hint: My main still has the commit</summary>

Your commit is safe on your new branch now. Move your `main` back to where the server's is. Module 2's common mistakes table has
the command.

</details>

<details>
<summary>Show the steps</summary>

1. Run `git push`. The server turns it down, because `main` is protected.
2. Run `git switch -c faster-brakes`. This creates a branch that includes your commit, and moves you to it.
3. Run `git push -u origin faster-brakes`. The server turns it down with "fetch first", because Dana already pushed to a branch
   called `faster-brakes`.
4. Run `git pull --no-rebase --no-edit origin faster-brakes`. In a real project, build and run the tests now, because nobody has
   tried both changes together.
5. Run `git push -u origin faster-brakes` again. This time, the server accepts it.
6. Run `git push origin v2.0`. The server turns it down, because release tags are protected.
7. Run `git tag -d v2.0`, and ask a maintainer to create the tag.
8. Run `git branch --force main origin/main`. This moves only your copy of `main` back to match the server's.

</details>

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check rejected-push
```

To start over, run `./labs/lab reset rejected-push`. This deletes your work in the lab.

## Why none of these needed --force

Each rejection was GitLab protecting something:

- **The protected branch** keeps `main` reviewed. Moving your commit to a branch kept your work, and your next step would be to
  open a merge request.
- **"Fetch first"** protected Dana's commit. Forcing your push would have erased it.
- **The protected tag** keeps releases deliberate. Only people the team chose can say "this is version 2.0".

When a push is rejected, read the message. It almost always tells you which of these happened.
