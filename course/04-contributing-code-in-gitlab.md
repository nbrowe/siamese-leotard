# 4. Contributing code in GitLab

In Synergy, you complete a task, and a build manager brings it together with everyone else's. In GitLab, you open a merge
request. GitLab tests your branch, a coworker reads it, and then it joins `main`.

That can feel slow at first. It's also how you find out about a mistake while it's still yours alone to fix.

## What you'll learn

- When to use a branch, and when to use a fork
- How to open a merge request and get it merged
- How to keep a fork up to date
- How to review faster with quick actions and comment templates
- What to do when GitLab rejects your push

## New terms

| Term | What it means |
|---|---|
| Merge request | A request to merge your branch, and the page where people review it |
| Fork | Your own copy of a project on the GitLab server |
| Upstream | The original project that you forked |
| Protected branch | A branch that only certain people can change directly |
| Reviewer | Someone you've asked to read your changes |
| Approval | A reviewer's agreement that your changes are ready |
| Code owner | Someone who's responsible for certain files |
| Quick action | A command that you type in a comment, such as `/approve` |

## GitLab concepts

### Why you can't push to main

Everyone builds on `main`, so a mistake there stops the whole team. Most projects make it a **protected branch**, which
means that changes have to arrive through a merge request. It isn't a sign that nobody trusts you. Senior developers use
merge requests too.

### What a merge request is for

A **merge request** says "please merge this branch into that one". It shows your changes, runs the project's tests, and
gives people a place to comment on each line. Small merge requests are reviewed faster and more carefully, so send one
change at a time.

<!-- demo: merge-request -->

### Branch or fork?

A **branch** lives inside the project. A **fork** is your own copy of the whole project on the server. Both lead to a merge
request.

| Use a branch when | Use a fork when |
|---|---|
| You're on the team and can push to the project | You can't push to the project |
| You're doing everyday work | You want to experiment without adding branches to the project |

You'll use a branch for most of your work. In this module you'll use a fork, so you can practice freely.

## The commands

### Contribute to switchyard from start to finish

Everyone who takes this course adds a file about themselves to the `crew` folder in `switchyard`. The examples use Sam, so
use your own name instead.

#### 1. Fork the project

Open `training/switchyard` in GitLab and select **Fork** in the upper-right corner. For **Project URL**, choose your own
namespace. Choose **All branches**, because you'll need one of the others in Module 5. Then select **Fork project**.

#### 2. Clone your fork

On your fork's page, select **Code** and copy the address. Then clone it:

```bash
git clone git@gitlab.example.com:sam/switchyard.git
cd switchyard
```

Git calls your fork `origin`, because that's where you cloned from. Add the original project too, and call it `upstream`, so
you can get your team's changes later:

```bash
git remote add upstream git@gitlab.example.com:training/switchyard.git
```

#### 3. Make your change on a branch

```bash
git switch -c add-sam
```

Create a file in the `crew` folder named after you, such as `crew/sam.md`, with a sentence about yourself:

```text
Sam Example drives the night freight.
```

Run `git status`. This time, the file is listed under "Untracked files", which means that Git has never seen it before. Stage
it and commit it as usual, then push your branch:

```bash
git add crew/sam.md
git commit -m "Add Sam to the crew"
git push -u origin add-sam
```

#### 4. Open a merge request

1. In your fork, select **Code > Merge requests**, then **New merge request**.
2. For the source branch, choose `add-sam` in your fork.
3. For the target branch, choose `training/switchyard` and `main`. Check this carefully, because it's easy to leave it
   pointing at your own fork.
4. Select **Compare branches and continue**.
5. Write a title that says what changes, and a description that says why. Then select **Create merge request**.

#### 5. Get it reviewed

GitLab starts building and testing your branch. Module 5 explains how that works. If it fails, fix the problem before you ask
anyone to review.

Ask for a review by choosing a reviewer on the right side of the page. If you can't choose one, ask a maintainer. If they ask for a change, make it on the same branch,
commit it, and push. The merge request updates itself, so you never need to open a second one.

Comments on your code are about the code, not about you. If you disagree with one, say why. If you don't understand it, ask.

#### 6. Update your fork

After your merge request is merged, the original project has your change, but your fork's `main` doesn't. Bring it up to
date:

```bash
git switch main
git pull --no-rebase --no-edit upstream main
git push origin main
```

The second command gets the latest `main` from the original project. The third sends it to your fork. Do this before you start
each new branch, and don't commit to `main` in your fork, or the two will drift apart.

GitLab may also show an **Update fork** button on your fork's page, which does the same thing.

<!-- demo: keeping-a-fork-current -->

### Quick actions

A **quick action** is a command that you type in a comment or a description. Put each one on its own line. It runs when you
save.

<!-- demo: quick-actions -->

| Quick action | What it does |
|---|---|
| `/request_review @dana` | Asks Dana for a review, or asks again after you've made changes |
| `/assign me` | Makes you responsible for the issue or merge request |
| `/label ~bug` | Adds a label |
| `/draft` and `/ready` | Marks a merge request as unfinished, or as ready for review |
| `/approve` | Approves a merge request |
| `/estimate 4h` | Records how long you expect the work to take |
| `/spend 1h 30m` | Records time you've spent |

**If your project uses Jira, log your time there.** Jira is the official place for it. Use `/spend` only if your project
doesn't use Jira.

### Comment templates

If you often write the same review comment, save it as a template and insert it whenever you need it. It works like a macro:

1. Select your avatar, then **Preferences**, then **Comment templates**.
2. Select **Add new**, give it a name, and type the comment. For example: "Please add a test that fails without this change."
3. When you're writing a comment, select the **Comment templates** icon in the toolbar and choose your template.

Edit the text before you post it, so it fits the code you're reviewing.

### Code owners

Some projects have a file called `CODEOWNERS`, which lists who's responsible for which files. In `switchyard`, it looks like
this:

```text
/src/ @example-owner
/crew/ @example-owner
```

If your merge request changes a file in `src`, GitLab shows that `example-owner` looks after it. In many projects, you can't
merge until an owner approves. You don't need to do anything special, but expect another reviewer, and ask them early if the
change is large.

## The same steps in VS Code

1. Select **Source Control**, open the **...** menu, and choose **Clone** to clone your fork.
2. Select the branch name in the bottom left corner to create a branch.
3. Make your change and commit it.
4. Select **Publish Branch**. If VS Code asks where, choose `origin`, which is your fork.
5. Open the merge request in your browser.

## Common mistakes

| What happened | What to do |
|---|---|
| GitLab says you aren't allowed to push to a protected branch | Move your commit to a new branch and push that instead. The lab shows you how. |
| Git rejects your push and says "fetch first" | Someone else pushed to the same branch. Pull, test, and push again. Don't use `--force`. |
| Nobody has seen your merge request | Check that it's in the original project, not in your fork, and that you've chosen a reviewer. |
| Your merge request includes changes that aren't yours | Your branch may have started from an old `main`. Update your fork, then merge `main` into your branch. |
| Your fork has only one branch | You chose **Only the default branch**. Run `git fetch upstream` to get the others from the original project. |
| Git won't delete a branch and says it "is not fully merged" | Stop and check, because the branch may have work you never pushed. Run `git log --oneline <branch>`. If the merge request says **Merged** and lists all of your commits, it's safe to run `git branch -D <branch>`. |

## The lab

1. In [rejected push](../labs/rejected-push/README.md), a practice server turns down three pushes, each for a different
   reason. You'll respond to each one without losing anyone's work.
2. Follow the steps above to add yourself to `switchyard`. You've finished when your merge request says **Merged**.

## Check yourself

Choose an answer for each question, then select **Show the answers** to check.

1. GitLab rejects your push because `main` is a protected branch. What do you do?

    - A. Move your commit to a new branch, push that, and open a merge request
    - B. Push again with `--force`
    - C. Ask a maintainer to remove the protection

2. A reviewer asks you to change something in your merge request. How do you make the change?

    - A. Close the merge request and open a new one
    - B. Paste the new code into a comment
    - C. Commit the change on the same branch and push it

3. When should you use a fork instead of a branch?

    - A. For every change
    - B. When you can't push to the project, or want to experiment
    - C. Only when you change files that have a code owner

<details>
<summary>Show the answers</summary>

1. **A.** Protected branches only take changes through merge requests. That's how `main` keeps working for everyone.
2. **C.** The merge request updates itself when you push, so the reviewer sees the new commit.
3. **B.** Use a branch for everyday work on a project you can push to.

</details>

## Recap

- **Protected branches keep `main` working.** In the lab, you moved your commit to a branch instead of forcing it.
- **A merge request is where review happens.** Push to the same branch to update it.
- **Use a branch for everyday work, and a fork when you can't push or want to experiment.**
- **Update your fork before you start something new.**
- **Quick actions and comment templates save time** on things you do often.

If you remember only one thing, remember that a rejected push is GitLab protecting someone's work. Read the message before you
do anything else.
