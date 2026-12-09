# Instructor guide

This guide is for whoever teaches the course. It assumes that someone has already followed [IMPLEMENTER.md](IMPLEMENTER.md).

Engineers can take the course by themselves, but most get further with someone to ask. Plan for about two hours of teaching each day,
and leave the rest for labs and real work.

## Before the first class

- [ ] Open the course website on the computer you'll present from, and step through an animation.
- [ ] Run each lab yourself. You'll remember the confusing parts.
- [ ] Check that every engineer can sign in to GitLab and is a member of the `training` group.
- [ ] Check that `switchyard` has a failed pipeline on its `broken-pipeline` branch. Module 5 starts there.
- [ ] Choose who'll review and merge the `switchyard` merge requests on day 4.
- [ ] Print a [command card](course/command-card.md) for everyone.
- [ ] Find out which projects use Jira. People will ask.

## The week

Present from the website. Explain an idea, step through its animation, then run the same commands in a terminal, so that people see both.

| Day | Teach | Hands-on | Make sure everyone leaves able to |
|---|---|---|---|
| 1 | [Setup](course/setup.md) and [Module 1](course/01-getting-familiar-with-git.md) | Setup, `first-push` | Commit a change and push it |
| 2 | [Module 2](course/02-developing-and-testing-with-git.md) | `upstream-conflict`, `tag-clash`, `lost-work` | Work on a branch, resolve a conflict, and test before committing it |
| 3 | [Module 3](course/03-navigating-gitlab.md) | The tour of `switchyard` | Find out who changed a line, and why |
| 4 | [Module 4](course/04-contributing-code-in-gitlab.md) | `rejected-push`, a merge request to `switchyard` | Get a merge request merged |
| 5 | [Module 5](course/05-understanding-automations.md) and [I broke it](course/recovery.md) | Fix the broken pipeline | Read a job log and fix the cause |

Setup takes longer than you expect. Ask people to start it before day 1, and keep the first hour free for anyone who's stuck.

The [advanced labs](course/advanced-git.md) are for people who finish early, or for a follow-up session.

## Talking points

- **Every lab after `first-push`:** the README gives a goal, with hints and the full steps folded away. Let people try for a few minutes
  before they open a hint, and ask what the message on their screen says before you give one yourself.
- **Day 1:** Committing saves your work, and pushing shares it. Come back to this all week, because it's the biggest change from Synergy.
- **Day 2:** Ask "what did each person want?" before anyone touches a conflict. Many people will keep the wrong side by themselves and see the test
  fail. If someone gets it right first time, ask them what would've happened if they'd kept only their own line.
- **Day 3:** Use blame on a real project that people know, and read the commit message out loud. If it's useless, you've made the case for good ones.
- **Day 4:** A rejected push is GitLab protecting someone's work. Nobody needs `git push --force` in this course, except in the `filter-repo` lab.
- **Day 5:** Break something on purpose and fix it in front of everyone.

## Where people get stuck

| What you'll hear | What's going on | What helps |
|---|---|---|
| "I checked it in, but nobody can see it" | They committed without pushing | `git status` says "ahead by 1 commit" |
| "How do I check out the file?" | They're looking for Synergy's check-out | They can just edit it. Warn them that `git checkout <file>` throws edits away. |
| "Who has this file locked?" | Some teams set Synergy up to allow only one version at a time | Nobody. Git combines the changes later. |
| "Git deleted my files" | They switched branches | The files are on the other branch |
| "I have conflicts in files I never touched" | Their branch is old | Merge `main` into it every day or two |
| "It won't let me push" | One of three different rejections | Ask them to read the message out loud |
| "I'm in a weird screen" | Vim, or a pager | [I broke it](course/recovery.md) has the keys |

## Lab answers

Each lab's answer is in its `solve.sh`, such as `labs/tag-clash/solve.sh`. It's a list of the commands an engineer would type.

To show an answer live, start the lab and run the commands yourself. To start a lab over:

```bash
./labs/lab reset tag-clash
```

Everything a lab creates is in `~/railcar-labs`, so you can delete that folder when the course is over.

The `switchyard` exercises don't have check scripts:

- **Module 3:** the answers are at the end of the module.
- **Module 4:** the engineer's merge request says **Merged**.
- **Module 5:** the fix has two parts. In `src/braking.adb`, add the missing semicolon, then change `Speed * 3` to `Speed * 2`.

## Between classes

- Close old merge requests in `switchyard`. The files in `crew` can stay.
- If someone fixed `broken-pipeline` in `switchyard` itself instead of in their fork, undo it with `git revert`.
- Write down the questions you couldn't answer, and add them to the module. The next class will ask them too.
