# railcar Stage 3 and 4 Implementation Plan

> **For agentic workers:** Use superpowers:executing-plans. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add the supporting pages, the advanced labs, and the instructor and implementer guides, then test everything that can be tested without Windows.

**Architecture:** The same as stages 1 and 2. Pages are Markdown files listed in `PAGES` in `build.py`. Labs are folders in `labs/`, tested by `tests/test-labs.sh`.

**Spec:** `docs/superpowers/specs/2026-12-02-railcar-design.md`

**Approval:** On 2026-12-03 the user asked for planning and building to continue overnight without waiting for a review of this plan. They will review the result.

## Global Constraints

Everything in the stage 2 plan's Global Constraints still applies. Also:

- Run every command that a page teaches, on Git 2.27 and Git 2.52.
- Mark anything about the target network that isn't confirmed as **Confirm**, so one search finds it.
- Labs check for their tool before they start, and say what's missing.
- Commit after each task.

## Review Focus

- **Bisect gives the wrong answer:** `gprbuild` can miss a change made within the same second, so `test.sh` must rebuild everything.
- **Recovery steps that make things worse:** each one says whether it's safe for commits that are already pushed.
- **FIPS mode:** some SSH key types are refused, so the setup page uses one that works everywhere.
- **`git filter-repo` refuses to run:** it wants a fresh clone, so the lab's steps make one.
- **The command card spills onto a second page:** check the PDF page count.

## Tasks

### Task 1: Advanced labs

**Files:** `labs/{bisect,lfs,worktree,filter-repo}/{README.md,start.sh,check.sh,solve.sh}`, `switchyard/test.sh`, `tests/test-labs.sh`

| Lab | Scenario | The check passes when |
|---|---|---|
| `bisect` | A test that passed in `v1.0` fails 15 commits later. Find the cause by hand, then with `git bisect run`. | The tag `first-bad` is on the commit that broke the test |
| `lfs` | A survey file is too big for Git. Track it with LFS before committing it. | The server has an LFS pointer, not the file |
| `worktree` | You're halfway through a change when a signal needs an urgent fix. Fix it in a second folder. | The fix is on the server, and the unfinished change is exactly as it was |
| `filter-repo` | Someone committed a password file long ago. Remove it from all history. | No commit on the server has the file, and everything else is still there |

- [ ] Make the lab tests skip a lab whose tool is missing, and confirm that the lab says so
- [ ] Write the labs, and run the tests in all three containers
- [ ] Follow each guide literally

### Task 2: Day-one setup, recovery, and Synergy to Git

**Files:** `course/{setup,recovery,synergy-to-git}.md`, `site/demos/{undoing-a-commit,finding-lost-work,check-in-or-commit}.js`

- [ ] **Setup:** Git version (and `rh-git227` on RHEL 7), name and email, line endings, pull settings, editor, SSH key, certificates, VS Code, one mention of `git gui`, then a first push to a new project in the engineer's own namespace
- [ ] **Recovery:** one heading per symptom, each with the fix and how to check that it worked
- [ ] **Synergy to Git:** terms and daily tasks side by side, checked against IBM's documentation

### Task 3: Advanced Git, team conventions, and the command card

**Files:** `course/{advanced-git,team-conventions,command-card,writing-in-gitlab}.md`, `site/demos/bisect.js`

- [ ] **Advanced Git:** when to use bisect, LFS, worktrees, and `filter-repo`, with a link to each lab
- [ ] **Team conventions:** a template with a recommendation for each decision and a blank for the team's answer
- [ ] **Command card:** everyday commands on one printed page
- [ ] **Writing in GitLab:** alerts, task lists, Mermaid diagrams, and suggestions. It's read in GitLab only, so it isn't in `PAGES`

### Task 4: Guides for instructors and implementers

**Files:** `INSTRUCTORS.md`, `IMPLEMENTER.md`, `tests/manual-checks.md`, `README.md`

- [ ] **Instructors:** pre-class checklist, five-day schedule, talking points, sticking points for Synergy users, lab answers, and resets
- [ ] **Implementer:** everything in the spec's Deployment section, in order
- [ ] **Manual checks:** `git gui` and VS Code checklists, and how to run the tests on Windows

### Task 5: Stage 4 test pass

- [ ] Run all tests in all containers, and every animation in Firefox
- [ ] Check every link and every heading link
- [ ] Get one fresh review of the stage, and fix what it finds
- [ ] Update the resume prompt, and leave the Windows steps ready to run
