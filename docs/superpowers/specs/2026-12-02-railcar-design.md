# railcar design

**Status:** approved 2026-12-02

## Purpose

Get a team of mixed skill levels working in Git and GitLab within a week, then
serve as their reference. The engineers are mainly Ada and C developers leaving
IBM Rational Synergy, and most are new to distributed version control.

The course succeeds if, after five days, an engineer can do these without help:

- Clone, branch, commit, push, and open a merge request.
- Resolve a conflict and test the result before committing it.
- Understand why a push was rejected and fix it without forcing.
- Read a failed pipeline and fix the cause.
- Recover from a common mistake using the recovery page.

Jira, Confluence, and merge request templates are out of scope.

## Constraints

- Git 2.27+, GitLab 18.11+ Premium, and no internet access.
- Workstations run RHEL 7, RHEL 9, or MSYS2 Git Bash on Windows 11.
- GitLab Pages serves the site and can reach no other server.
- The site is built on RHEL 9, in CI or on a workstation.
- Ada code builds with AdaCore's `gprbuild`.
- People will maintain everything by hand, offline.

## Repo layout

| Path | Contents |
|---|---|
| `README.md` | What the course is, where to start, how to edit and build it |
| `INSTRUCTORS.md` | Schedule, talking points, sticking points, lab solutions |
| `IMPLEMENTER.md` | Deployment checklist |
| `course/` | One Markdown file per topic |
| `site/` | Page template, stylesheet, and animation code |
| `build.py` | Turns `course/` into the website |
| `labs/` | Lab scripts and instructions |
| `switchyard/` | Files used to generate the shared practice project |
| `tests/` | Lab tests and manual checklists |
| `.gitlab-ci.yml` | Builds and publishes the site |

`public/` holds the built site and isn't committed.

## Course pages

| Page | Covers | Animations |
|---|---|---|
| 1. Getting familiar with Git | Local vs. shared history, commits, pushing | Edit to commit to push; two people sharing a server |
| 2. Developing and testing with Git | Branches, merging, rebasing, tags, stashing | Branch and merge; resolve and test a conflict; rebase; clashing tags |
| 3. Navigating GitLab | Projects, issues, history, search, permissions | Finding your way around a project |
| 4. Contributing code in GitLab | Forks, merge requests, approvals, quick actions, comment templates, CODEOWNERS primer | Life of a merge request; keeping a fork current; quick actions |
| 5. Understanding automations | Pipelines, jobs, runners, reading failures | A pipeline that fails, then passes |
| Day-one setup | SSH keys, certificates, identity, line endings, Git version check | None |
| "I broke it" recovery | Symptom, fix, and how to check that it worked | Undoing a commit; finding lost work |
| Synergy to Git | Terms and daily tasks, side by side | Synergy check-in vs. Git commit and push |
| Advanced Git | Bisect, LFS, worktrees, `filter-repo` | Bisect |
| Team conventions | Template to fill in | None |
| Command card | Everyday commands, on one printed sheet | None |

Each module page follows the same order: what you'll learn, new terms, concepts, the
commands, the same steps in VS Code, common mistakes, the lab, a short
multiple-choice quiz with its answers folded away below it, and a recap of what was learned. The recap ties the lab back to the goals at the top of the
page. `git gui` gets one short mention on the setup page.

Modules read like a patient coworker walking a fairly new engineer through the move
from Synergy. Each explains why a step matters, and follows a small example file through
real changes and real Git output.

`course/writing-in-gitlab.md` is read in GitLab only. It shows alerts, task
lists, and Mermaid diagrams, and the site links to it.

## Website

### Build

`python3 build.py` reads an ordered list of pages at the top of the script. For
each one, it renders the Markdown with `python3-markdown`, puts it in the
template, and writes it to `public/`. It also:

- Turns links between pages into `.html` links, and links to other repo files into
  GitLab links.
- Stops with an error if a link points to a missing file or a marker names a
  missing animation.
- Writes `everything.html`, which is the whole course on one page for printing.

### Animations

A Markdown file places an animation with a comment, which GitLab hides:

```markdown
<!-- demo: rebase -->
```

Each animation is a list of steps in `site/demos/`. A step has the command, a
sentence of explanation, and what to draw: either a commit graph or a row of
labeled boxes. One shared script draws them and handles the Back and Next buttons.

All steps are on the page at once and the screen shows one at a time. Printing
shows them all as a numbered list, with no extra code.

Pages use plain JavaScript, load nothing from other sites, and also work when
opened from disk. They can be used by keyboard, don't rely on color alone, and
respect the browser's reduced-motion setting.

### Publishing

Merge requests build the site as a check. Merges to `main` publish it with
GitLab's `pages: true` setting, because naming the job `pages` is deprecated in
18.11. The container image is one variable at the top of the file.

## Labs

Engineers run labs from their clone of `railcar`:

```bash
./labs/lab start tag-clash
./labs/lab check tag-clash
./labs/lab reset tag-clash
```

Each lab lives in `labs/<name>/` with its instructions and three short scripts:
`start.sh`, `check.sh`, and `solve.sh`. Instructors can use the last one as the
answer, and the tests use it too.

`first-push` walks through every command. After that, a lab whose commands are
already on a course page gives the goal and lets the engineer work it out. Hints,
then the full steps, are folded away in `<details>` blocks, and a short section
after the check explains why it mattered. Labs for tools that the course
introduces only in the lab, and labs that rewrite history, stay as walkthroughs.

Labs run in `~/railcar-labs/<name>`, with a local bare repo acting as the server
and scripted commits from a "coworker". Reset deletes only folders that the lab
script created. Labs never change the engineer's global Git settings.

| Lab | Module | The check passes when |
|---|---|---|
| `first-push` | 1 | The engineer's commit is on the server |
| `upstream-conflict` | 2 | The engineer's branch has both people's changes and passes its tests, and `main` hasn't changed |
| `tag-clash` | 2 | The local tag matches the server's, which hasn't changed |
| `lost-work` | 2 | The deleted commit is back on a branch |
| `rejected-push` | 4 | The work reached the server without changing protected branches or tags, or losing the coworker's commit |
| `bisect` | Advanced | The engineer has tagged the commit that broke the test |
| `lfs` | Advanced | The large file is committed as an LFS pointer |
| `worktree` | Advanced | The urgent fix is committed and the unfinished work is untouched |
| `filter-repo` | Advanced | The unwanted file is gone from all history |

`upstream-conflict` and `bisect` need `gprbuild`, and say so if it's missing.

In `upstream-conflict`, the engineer starts with an uncommitted change on `main`,
moves it to a `wet-track` branch, and merges the newer `main` into it, as in
Module 2. Both people change the same calculation, and each adds a
test. Keeping only one side compiles but fails the other person's test. The
instructions have engineers run the tests before committing the merge.

## switchyard

`labs/make-switchyard.sh` creates a ready-to-push repo from the files in
`switchyard/`. It's a small Ada program with a Bash test script, a pipeline, a
CODEOWNERS file, and a branch whose pipeline fails on purpose.

- **Module 3:** a guided tour of the project
- **Module 4:** fork it, make a change, and open a merge request back to it
- **Module 5:** fix the failing branch in your fork

Engineers must choose **All branches** when forking, or they won't get the failing
branch.

## Deployment

`IMPLEMENTER.md` will cover:

1. Moving the repo to the target network.
2. Replacing placeholders. Every server name uses `example.com`, so one search
   finds them all.
3. Preparing two images: RHEL 9 with `python3-markdown` for the site, and one with
   `gprbuild` for `switchyard`. Pipelines in engineers' forks must be able to pull
   the second one.
4. Creating the `training` group and the `switchyard` project.
5. Protecting `main` and release tags, and turning on required code owner approval.
6. Making the Pages site visible to everyone.
7. A smoke test of the site, a fork, a merge request, and a pipeline.

The smoke test will also confirm GitLab behavior that I can't test here, such as
quick actions running from a comment template. The 18.11 docs don't mention it.

## Testing

`tests/test-labs.sh` runs every lab and confirms that its check fails before
`solve.sh` and passes after. It's a plain shell script with no framework.

| Where | What runs |
|---|---|
| CentOS 7 container, Git 2.27 | All labs except the two that need `gprbuild` |
| AlmaLinux 9 container | All labs except the two that need `gprbuild` |
| Debian container | All labs, plus the `switchyard` build, with the open-source `gprbuild` |
| Windows 11 VM | All labs, once the VM exists |
| Firefox | Every page, on screen and in print layout |
| By hand, by the user | `git gui` and VS Code checklists |

## Left out

These can be added later if people ask for them:

- **Site search:** the browser's Find works on `everything.html`.
- **Progress tracking:** the labs and quizzes already show whether someone gets it.
- **A simulated terminal:** engineers practice in a real one.

## Build order

1. Page layout, animations, Pages pipeline, Module 1, and the `first-push` lab.
   Stop for review.
2. Modules 2–5, their labs, and `switchyard`.
3. Supporting pages, advanced labs, and the instructor and implementer guides.
4. Full test pass.
