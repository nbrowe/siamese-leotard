# Lab: remove a file from history

Months ago, someone committed a recording of a station announcement. They deleted it in the next commit, but Git remembers everything, so every
clone still downloads it.

`git filter-repo` rewrites history as if the file had never been there. It's powerful, and it's disruptive, because later commits are replaced.
**On a real project, agree on it with your maintainers first.** You need `git-filter-repo`.

**Don't use this for passwords.** GitLab keeps copies of old changes in its database, so the password could still be seen. [I broke
it](../../course/recovery.md#i-committed-a-password-or-another-secret) explains what to do instead.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start filter-repo
cd ~/railcar-labs/filter-repo/work
```

## See the problem

1. Run `ls`. There's no `recording.wav`.
2. Run `git log --oneline --all -- recording.wav`. Two commits still mention it, and one of them has the whole file.
3. Run `du -sh .git` to see how much space the history takes up.

## Rewrite the history

`git filter-repo` works only in a fresh clone, so that you always have the original to go back to if something goes wrong.

1. Make a fresh clone next to your `work` folder. `--no-local` is needed only because this practice server is on your own computer:

   ```bash
   cd ..
   git clone --no-local server.git clean
   cd clean
   ```

2. Remove the file from every commit. `--path` chooses the file, and `--invert-paths` means "keep everything except this":

   ```bash
   git filter-repo --invert-paths --path recording.wav
   ```

3. Run `git log --oneline`. The two commits for the recording are gone, and "Add last train" has a new ID. Run `du -sh .git` again, and the history is tiny.
4. `git filter-repo` disconnects the clone from its server, so that you can't push by accident. Connect it again, and replace the server's
   history:

   ```bash
   git remote add origin ../server.git
   git push --force origin main
   ```

This is the rare time when a forced push is right. You mean to replace the history, and your team knows about it. On GitLab, `main` is usually
protected, so a maintainer would do this part.

## Why everyone needs a fresh clone

Your `work` folder still has the old history. If you ran `git pull` there, Git would merge the old commits back in, and your next push would put the
recording back on the server.

After a rewrite, everyone has to delete their old clone and make a new one. On GitLab, a maintainer also needs to run a cleanup in **Settings > Repository >
Repository maintenance** before the server gets its space back.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check filter-repo
```

To start over, run `./labs/lab reset filter-repo`. This deletes your work in the lab.
