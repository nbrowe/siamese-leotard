# Lab: first push

In this lab, you'll add your name to a crew list and push it to a practice server. These are
the same steps you'll use for real code.

The lab gives you your own clone of a small project. Its "server" is only a folder on your
computer, so you can't affect anyone else.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start first-push
cd ~/railcar-labs/first-push/work
```

The project has one file, `crew.txt`, with one name in it:

```text
Dana Example
```

## Change the file

1. Open `crew.txt` in any editor. You don't need to check it out first.
2. Add your name on a new line and save the file. It should look like this, with your own
   name:

   ```text
   Dana Example
   Your Name
   ```

3. Run `git status`. Git lists `crew.txt` as modified.
4. Run `git diff`. Your name is on a line that starts with `+`, because you added it.

## Commit it

1. Run `git add crew.txt` to stage your change. This puts it in Git's index, ready for your
   next commit.
2. Run `git commit -m "Add my name to the crew list"` to save it.
3. Run `git status` again. It says your branch is ahead of `origin/main` by 1 commit. Your
   change is saved on your computer, but the server doesn't have it yet.

## Push it

Run `git push`. This sends your commit to the server.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check first-push
```

If it says "Not yet", read the hint and run `git status` in the lab folder to see which step is
left.

To start over, run `./labs/lab reset first-push`. This deletes your work in the lab.
