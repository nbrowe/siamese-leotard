# From Synergy to Git

You already know how to manage changes. This page helps you find the Git version of what you did in IBM Rational Synergy and Rational
Change.

Few of these match exactly, because the tools are built differently. The comparisons follow IBM's guides for Synergy 7.1. Your team may have
used Synergy in its own way, so a senior developer should check the items marked **Confirm**.

## The biggest difference

In Synergy, the database knows what you're doing all the time. It knows which files you've checked out, and it keeps your work area up to
date.

Git tells the server nothing until you push. You work in your own complete copy, and you decide when to share your work and when to get everyone
else's.

<!-- demo: check-in-or-commit -->

## Words

| In Synergy or Change | In Git or GitLab | What's different |
|---|---|---|
| Database | The GitLab server | Every clone has the full history too, so you can work without the server. |
| Project | Repository, or GitLab project | You get the whole project at once. |
| Work area | Your clone | Git never changes it unless you tell it to. |
| Object version | A file in a commit | Git saves a version of the whole project, not of each file. |
| Task | Branch | A branch holds the commits for one piece of work. |
| Check out | Nothing | You just edit the file. `git checkout` does something else, and it can throw away your edits. |
| Check in | `git commit`, then `git push` | Committing saves your work. Pushing shares it. |
| Complete a task | Merge request | Someone reviews your work before it joins `main`. |
| Update | `git pull` | You choose when. |
| Parallel versions | Branches, or a conflict | Git combines most of them by itself. |
| Baseline or release | Tag | A tag names one commit. |
| Build manager's integration testing | Pipeline | GitLab builds and tests every push. **Confirm** who merges and releases now |
| Change request | Issue, or a Jira ticket | **Confirm** which one your project uses |

## Everyday jobs

| To do this | In Synergy | In Git |
|---|---|---|
| Start a piece of work | `ccm task -default <task>` | `git switch -c <branch>` |
| Edit a file | `ccm co <file>`, then edit it | Edit it |
| Add a new file | `ccm create <file>` | Create it, then `git add <file>` |
| Rename or move a file | `ccm move <old> <new>` | `git mv <old> <new>` |
| Save your work | `ccm ci <file>` | `git add <file>`, then `git commit` |
| Finish a piece of work | `ccm task -complete default` | `git push`, then open a merge request |
| Get everyone's latest work | `ccm update` | `git pull` |
| See a file's versions | The History window | `git log -p <file>`, or **History** in GitLab |
| Combine parallel versions | Merge | `git merge`, then test |

## Things that don't have a match

- **States such as working, integrate, and released:** a commit doesn't have a state. Where it is tells you the same thing: on your computer, on a branch,
  on `main`, or under a release tag.
- **Syncing your work area:** your files are the work area, so there's nothing to sync.
- **Release and purpose settings:** teams use branches and tags for this. **Confirm** your team's rules on the [team conventions](team-conventions.md)
  page.

## Habits to change

| Old habit | New habit |
|---|---|
| Check out a file before you touch it | Create a branch, then edit anything you like |
| Check in when the whole task is done | Commit several times a day, whenever something works |
| Assume that checked-in work is shared | Push, and open a merge request |
| Let the build manager find problems between tasks | Merge `main` into your branch and run the tests yourself |
