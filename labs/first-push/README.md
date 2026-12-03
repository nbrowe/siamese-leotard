# Lab: first push

You'll add your name to a crew list and push it to a practice server.

Start the lab from your `railcar` folder:

```bash
./labs/lab start first-push
cd ~/railcar-labs/first-push/work
```

## Steps

1. Open `crew.txt` in an editor, add your name on a new line, and save it.
2. Run `git status`. Git lists `crew.txt` as modified.
3. Run `git diff` to see your change.
4. Run `git add crew.txt` to stage it.
5. Run `git commit -m "Add my name to the crew list"`.
6. Run `git status` again. Your branch is ahead of `origin/main` by 1 commit, so the
   server doesn't have your change yet.
7. Run `git push`.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check first-push
```

To start over, run `./labs/lab reset first-push`. This deletes your work in the lab.
