# Lab: large files

You have a 5 MB track survey to add to your project. Git keeps every version of every file forever, and each clone gets all of
them. A few large files that change often can make a project painfully slow for everyone.

**Git LFS** (Large File Storage) solves this. Git keeps a tiny pointer, and the file itself is stored separately and downloaded
only when it's needed. You need `git-lfs`.

## Start the lab

Run these commands from your `railcar` folder:

```bash
./labs/lab start lfs
cd ~/railcar-labs/lfs/work
```

## Add the file

1. Run `ls -lh` to see `survey.bin`. Don't add it yet.
2. Run `git lfs install --local` to turn on LFS for this project. On your own computer, you'd normally run `git lfs install` once, and
   it would work for every project.
3. Run `git lfs track "*.bin"`. The quotes matter. This writes a rule to a file called `.gitattributes`, so that every `.bin` file uses
   LFS from now on.
4. Run `git add .gitattributes survey.bin`. Commit the rule with the file, so your coworkers' copies of Git follow it too.
5. Run `git commit -m "Add track survey"`, then `git push`.

## See what Git stored

Run `git lfs ls-files` to list the files that LFS is looking after. Then run `git show HEAD:survey.bin` to see what Git itself has:

```text
version https://git-lfs.github.com/spec/v1
oid sha256:90cc032720773075415bb2f0db9f1fd53bcbbff47ad74f6ea33a301281b60a55
size 5000000
```

Those three lines are the pointer. Your `oid` will be different. Your own folder still has the whole file, so you can use it as usual.

**Track the file before you add it.** If you commit a large file first, it's already in the history, and turning on LFS later doesn't
take it out.

## Check your work

Go back to your `railcar` folder and run:

```bash
./labs/lab check lfs
```

To start over, run `./labs/lab reset lfs`. This deletes your work in the lab.
