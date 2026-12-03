# Advanced Git

You won't need these tools every week. When you do, they can save you a day. Read the first table so that you know they exist, and
come back when you recognize the problem.

| Your problem | The tool | Lab |
|---|---|---|
| Something used to work, and nobody knows which change broke it | Bisect | [bisect](../labs/bisect/README.md) |
| You need to store large files, such as recordings or test data | Git LFS | [lfs](../labs/lfs/README.md) |
| You need to work on two branches at the same time | Worktrees | [worktree](../labs/worktree/README.md) |
| An enormous file has to be removed from the project's whole history | `git filter-repo` | [filter-repo](../labs/filter-repo/README.md) |

You should be comfortable with Modules 1 and 2 first.

## Find the commit that broke something

`git bisect` searches your history by halves. You tell it one commit that has the problem and one that doesn't. It takes you to the
middle, you test, and it rules out half of what's left. A thousand commits take about ten tests.

<!-- demo: bisect -->

```bash
git bisect start HEAD v1.0
git bisect run ./test.sh
git bisect reset
```

The first line gives the bad commit, then the good one. The second runs your tests on each commit that Git picks. The third takes you back to
where you started.

Any command works if it succeeds on a good commit and fails on a bad one. If you have to look at the result yourself, leave out the second
line, and run `git bisect good` or `git bisect bad` after each test.

Bisect works best when every commit builds, which is another reason to make small commits that work.

## Store large files

Git keeps every version of every file, and each clone downloads all of them. That's fine for source code. It isn't fine for a 200 MB recording
that changes every week.

**Git LFS** keeps a tiny pointer in Git and stores the real file separately:

```bash
git lfs install
git lfs track "*.bin"
git add .gitattributes survey.bin
git commit -m "Add track survey"
```

You run the first line once on each computer, and the second once for each type of file in a project.

- **Track files before you add them.** Otherwise, they go into the history whole.
- **Everyone needs `git-lfs` installed.** Without it, people see a small text file where the real one should be.
- **Don't use it for build results.** If you can make the file again, add it to `.gitignore` instead.

## Work on two branches at once

A **worktree** is a second folder for the same repository, with a different branch in it. It's useful when an urgent fix comes in and you don't
want to disturb what you're doing:

```bash
git worktree add -b urgent-fix ../urgent-fix origin/main
git worktree remove ../urgent-fix
```

The first line creates the folder and the branch. The second deletes the folder when you're done, and keeps the branch.

A stash, which Module 2 covers, is better for a quick interruption. A worktree is better when the interruption will take a while, or when your
project takes a long time to build.

## Remove a large file from history

Deleting a file doesn't remove it from older commits, so every clone still downloads it. If someone commits an enormous file by mistake, `git filter-repo` can
rewrite history as if it had never been there:

```bash
git filter-repo --invert-paths --path recording.wav
```

**Don't do this by yourself.** It replaces the commits made since the file was added, so everyone has to throw away their clones and make new ones. Agree on it with
your project's maintainers first.

**Don't use it for passwords or other secrets.** GitLab keeps copies of old changes in its database, where the secret could still be seen. Change the password first,
then have the project's owner use **Remove blobs** or **Redact text**, in **Settings > Repository > Repository maintenance**.
