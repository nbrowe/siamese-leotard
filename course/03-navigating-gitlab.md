# 3. Navigating GitLab

So far, you've worked with Git on your own computer. GitLab is where your team's work comes together. It's a
website that stores the server's copy of each project, and adds the things a team needs around it: discussions,
reviews, plans, and automatic tests.

This module is a guided tour. You'll look around a small practice project called `switchyard`, where you can't break
anything that matters.

## What you'll learn

- How projects are organized, and how to find one
- How to read a file's history, and see who changed a line and why
- How to search a project
- How to create an issue
- What your role lets you do

## New terms

| Term | What it means |
|---|---|
| Project | One repository in GitLab, with its issues, merge requests, and settings |
| Group | A folder that holds related projects |
| Namespace | The group or person that a project belongs to. In `training/switchyard`, it's `training`. |
| Issue | A record of something to fix, build, or discuss |
| Role | What you're allowed to do in a project, such as Developer or Maintainer |

## GitLab concepts

### Git and GitLab are different things

**Git** is the program on your computer that records changes. **GitLab** is the website that your team shares. When
you run `git push`, Git sends your commits to GitLab. When the network is down, Git keeps working, and you can push
later.

### Where things went

| In Synergy or Change | In GitLab |
|---|---|
| The shared database | A project |
| The history of an object | The history of a file |
| A change request | An issue |
| Completing a task | A merge request, which Module 4 covers |

These aren't exact matches, but they'll tell you where to look. **If your team uses Jira, your tasks are there instead of
in GitLab issues.** Ask your team lead if you aren't sure.

### The commit message is how you find out why

GitLab can show you who changed any line and when, but only the commit message can tell you why. Once you've used history
to solve a problem, you'll start writing better messages yourself.

<!-- demo: finding-your-way -->

## A tour of switchyard

### 1. Find the project

In the top bar, select **Search or go to**, type `switchyard`, and select `training/switchyard`. Your course instructor
can give you the link if you can't find it.

The page shows the project's files, with its `README.md` below them. Most projects explain themselves here, so it's the
best place to start.

The left sidebar has everything else. These are the parts you'll use most:

| Select | To see |
|---|---|
| **Code > Repository** | The files |
| **Code > Commits** | Every change, newest first |
| **Code > Branches** | Work in progress |
| **Code > Merge requests** | Changes waiting for review |
| **Build > Pipelines** | The results of automatic builds and tests |
| **Plan > Work items** | Issues |

### 2. Read a file's history

Select **Code > Repository**, then `src`, then `braking.adb`. Above the code, select **History** to list every commit that
changed this file. Select a commit to see what it changed, in the same format as `git diff`.

### 3. Find out who changed a line

Go back to `braking.adb` and select **Blame**. The name sounds harsh, but it only shows the last commit that changed each
line. Use it to find the person who can explain something, or the message that already does.

### 4. Compare two versions

Select **Code > Compare revisions**. Choose `broken-pipeline` as the source and `v1.0` as the target, then select
**Compare**. GitLab shows what changed between the release and the branch. This is handy when something worked in the last
release and doesn't now.

### 5. Search

To find a file by name, press `t` anywhere in the project and start typing.

To find text inside files, select **Search or go to** while you're in the project, type what you're looking for, and press
Enter. The list on the left lets you search commits, issues, and merge requests too.

### 6. See what you're allowed to do

Your role in a project decides what you can do there. Each role includes everything in the rows above it:

| Role | Can also |
|---|---|
| Guest | Create issues |
| Reporter | Read the code |
| Developer | Push to unprotected branches, and create and approve merge requests |
| Maintainer | Push to protected branches and manage the project's members |
| Owner | Control everything, including deleting the project |

These are GitLab's usual rules. Anyone can read a public project's code, and a project can make some rules stricter. If
you can't do something you need to, ask a maintainer.

## Common mistakes

| What happened | What to do |
|---|---|
| The code in GitLab doesn't match yours | Check the branch name above the file list. You may be looking at a different branch, or you may have commits you haven't pushed. |
| You can't find a project | You may not be a member. Ask the project's owner for access. |
| You can't find your tasks | Your team may use Jira instead of GitLab issues. |
| You edited a file in the browser and it went to the wrong place | GitLab commits browser edits to a branch. Check **Code > Branches** to find it. |

## The lab

Use the tour to answer these questions about `switchyard`. Try each one before you look at the answers.

1. Which commit added the tests?
2. Which commit last changed the line `return Speed * 2;` on `main`?
3. How many files are different between `v1.0` and `broken-pipeline`?
4. Which file sets `ADA_IMAGE`?
5. Which file lists the people who approve changes to `src`?

Next, create an issue:

1. Select **Plan > Work items**, then **New item**. Make sure the type is **Issue**.
2. Use the title "Practice issue from" and your name, then select **Create issue**.
3. Add a comment that says only `/close`. This is a quick action, and it closes the issue when you save the comment.
   Module 4 has more of them.

<details>
<summary>Show the answers</summary>

1. "Add tests". Open `tests/test_braking.adb` and select **History**.
2. "Add stopping distance program". Open `src/braking.adb` and select **Blame**.
3. One, `src/braking.adb`. Use **Compare revisions**.
4. `.gitlab-ci.yml`. Search for `ADA_IMAGE`.
5. `.gitlab/CODEOWNERS`. Search for `src`, or press `t` and type "owners".

</details>

## Check yourself

Choose an answer for each question, then select **Show the answers** to check.

1. The network is down. What can you still do?

    - A. Nothing, because Git needs GitLab
    - B. Only read files you've already opened
    - C. Commit on your computer, and push when the network is back

2. You want to know why a line of code was changed. Where do you look?

    - A. **Blame**, then the message of the commit it shows
    - B. The project's `README.md`
    - C. **Build > Pipelines**

3. Something worked in release `v1.0` and doesn't work on a branch. What's the quickest way to see what changed?

    - A. Read every commit since the release
    - B. Use **Code > Compare revisions** with the branch and `v1.0`
    - C. Create an issue and wait for someone to explain it

<details>
<summary>Show the answers</summary>

1. **C.** Git runs on your computer. You need GitLab only to share your work or get your team's.
2. **A.** Blame shows who changed each line last, and the commit message says why.
3. **B.** Compare revisions shows every difference between the two versions on one page.

</details>

## Recap

- **Git runs on your computer, and GitLab is the website your team shares.**
- **History and blame tell you who changed something, and the commit message tells you why.** You used them to answer the
  first two questions.
- **Search and compare save you from reading everything.**
- **Your role decides what you can do.** If you're stuck, ask a maintainer.

If you remember only one thing, remember that **Search or go to** can take you almost anywhere.
