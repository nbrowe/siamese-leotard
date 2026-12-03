# Lab: remove a file from history

Months ago, someone committed a file of passwords. They noticed and deleted it in the next commit, but Git remembers everything. Anyone who
clones the project can still read it.

`git filter-repo` rewrites history as if the file had never been there. It's powerful, and it's disruptive, because every later commit is
replaced. **On a real project, agree on it with your maintainers first, and change the passwords before you do anything else.** You need
`git-filter-repo`.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start filter-repo
cd ~/railcar-labs/filter-repo/work
```

## See the problem

1. Run `ls`. There's no `passwords.txt`.
2. Run `git log -p --all -- passwords.txt`. There's the password, for anyone to read. Press `q` to leave if the output fills the screen.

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
   git filter-repo --invert-paths --path passwords.txt
   ```

3. Run `git log --oneline`. The two commits that only touched the passwords are gone, and the rest are still there with new IDs.
4. `git filter-repo` disconnects the clone from its server, so that you can't push by accident. Connect it again, and replace the server's
   history:

   ```bash
   git remote add origin ../server.git
   git push --force origin main
   ```

This is the rare time when a forced push is right. You mean to replace the history, and your team knows about it. On GitLab, `main` is usually
protected, so a maintainer would do this part.

## Why everyone needs a fresh clone

Your `work` folder still has the old history. If you ran `git pull` there, Git would merge the old commits back in, and your next push would put
the password back on the server.

After a rewrite, everyone has to delete their old clone and make a new one. That's why changing the password matters more than removing the file:
you can't be sure that nobody has a copy.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check filter-repo
```

To start over, run `./labs/lab reset filter-repo`. This deletes your work in the lab.
