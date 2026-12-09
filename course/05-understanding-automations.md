# 5. Understanding automations

You've probably heard someone say "it works on my machine". Every computer is a little different, so code that works on yours
can still fail for everyone else.

GitLab solves this by building and testing your code on a clean computer every time you push. This is called **CI/CD**, short for
continuous integration and continuous delivery. In this module, you'll learn to read the results and fix what's broken.

## What you'll learn

- What happens in GitLab after you push
- How to read the file that controls it
- How to find out why something failed, and fix it

## New terms

| Term | What it means |
|---|---|
| Pipeline | Everything GitLab runs for one push |
| Job | One task in a pipeline, such as building the program |
| Stage | A group of jobs that run at the same time |
| Runner | The computer that does the work |
| Image | A ready-made set of tools for a job, such as a compiler |
| Job log | Everything a job printed while it ran |

A pipeline **stage** has nothing to do with **staging** a file. They only share a name.

## GitLab concepts

### A pipeline runs when you push

When you push, GitLab looks for a file called `.gitlab-ci.yml` in your project. It lists the jobs to run. GitLab gives each job to a
runner, which starts with a clean copy of your code and the tools from the image.

Stages run in order. If a job fails, the later stages usually don't run, because there's no point in testing a program that didn't
build.

### A failed pipeline is early news

Everyone breaks a pipeline sooner or later. It means that a problem was caught before it reached your coworkers, which is the whole
point. Don't hide it. Read it, fix it, and push again.

<!-- demo: fixing-a-pipeline -->

## The commands

### Read the pipeline file

This is the main part of `.gitlab-ci.yml` in `switchyard`:

```yaml
variables:
  ADA_IMAGE: registry.example.com/training/gprbuild:latest

default:
  image: $ADA_IMAGE

stages:
  - build
  - test

build-program:
  stage: build
  script:
    - gprbuild -p -P switchyard.gpr

run-tests:
  stage: test
  script:
    - ./test.sh
```

Here's what each part does:

- `variables` gives a name to the image's address, so it's easy to find and change.
- `default` tells every job to use that image, which includes the Ada compiler.
- `stages` puts the stages in order, so `build` runs before `test`.
- `build-program` and `run-tests` are the jobs. The lines under `script` are ordinary commands, and you can run the same ones on your
  own computer.

Indentation matters in this file. Use spaces, not tabs.

### Fix a broken pipeline

The `switchyard` project has a branch called `broken-pipeline`, which fails on purpose. Follow along here first, then fix it yourself
in the lab.

#### 1. Find the job that failed

In `training/switchyard`, select **Build > Pipelines**. Find the failed pipeline for `broken-pipeline` and select it to see its jobs, then select the job with the red mark. This
opens the **job log**.

Logs can be long, so look for the first error instead of the last. Later errors are often caused by the first one:

```text
braking.adb:11:23: error: missing ";"
gprbuild: *** compilation phase failed
```

This says that `braking.adb` is missing a semicolon on line 11, at column 23.

#### 2. Fix it on your computer

Line 11 looks like this:

```ada
      return Speed * 3
```

Add the semicolon and save the file. You could push now and wait for GitLab to tell you whether it worked. It's faster to run the
same command that the pipeline runs:

```bash
./test.sh
```

```text
FAIL: dry track: expected 20, but got 30
```

The program builds now, but a test fails. The pipeline never got this far, because it stopped at the first problem.

#### 3. Find out which side is wrong

When a test fails, either the code or the test is wrong. Read both before you change anything. The test expects a train at speed 10 to
need 20 meters, so the code should multiply by 2, not 3:

```ada
      return Speed * 2;
```

Run `./test.sh` again:

```text
pass: dry track
```

#### 4. Push the fix

Commit the fix and push it. GitLab starts a new pipeline by itself. When both jobs have a green mark, you're done.

## The same steps in VS Code

1. Select the branch name in the bottom left corner and switch to the broken branch.
2. Fix the file, then run `./test.sh` in the terminal.
3. Commit the fix and select **Sync Changes**.
4. Read the new pipeline in your browser.

## Common mistakes

| What happened | What to do |
|---|---|
| You fixed the last error in the log and nothing improved | Start with the first error. It often causes the rest. |
| You ran the job again without changing anything, and it failed again | If the log shows an error in your code, running it again won't help. Try that only when the problem was outside your code, such as the network. |
| You turned off a test to make the pipeline pass | Put it back. The test found something. If the test itself is wrong, fix it and explain why in your merge request. |
| It works on your computer but not in GitLab | You may have a file that you haven't committed. Run `git status` and look for untracked files. |
| The job says it's stuck or pending | No runner is free, or none can run this job. Wait a few minutes, then ask a GitLab administrator. |
| The job can't get its image | The address may be wrong, or your fork may not be allowed to use it. Ask your instructor or a GitLab administrator. |

## The lab

Fix the `broken-pipeline` branch in your fork of `switchyard`. If you haven't made a fork yet, follow the first two steps of
[Module 4](04-contributing-code-in-gitlab.md#contribute-to-switchyard-from-start-to-finish).

1. In your clone, switch to the branch:

    `git switch --track origin/broken-pipeline`

    If Git says that `origin/broken-pipeline` doesn't exist, your fork has only the default branch. Run `git fetch upstream`, then
    `git switch -c broken-pipeline upstream/broken-pipeline`.

2. Run `./test.sh` and read the first error.
3. Fix it, and keep running `./test.sh` until everything passes.
4. Commit your fix, then run `git push -u origin broken-pipeline`.
5. Open **Build > Pipelines** in your fork and watch the new pipeline.

You've finished when both jobs pass. Don't open a merge request for this one, so that the branch stays broken for the next person.

## Check yourself

Choose an answer for each question, then select **Show the answers** to check.

1. A job log shows a dozen errors. Which one do you fix first?

    - A. The last one
    - B. The longest one
    - C. The first one

2. The program builds now, but a test fails. What do you do?

    - A. Turn off the test so the pipeline passes
    - B. Read the code and the test to find out which one is wrong
    - C. Run the job again

3. Your code works on your computer but fails in GitLab. What's a likely cause?

    - A. A file you haven't committed. Run `git status` to check.
    - B. GitLab is running an old copy of your code
    - C. Your computer is faster than the runner

<details>
<summary>Show the answers</summary>

1. **C.** Later errors are often caused by the first one.
2. **B.** A failing test is information. Running the job again won't change your code, and turning off the test hides the problem.
3. **A.** The runner starts from a clean copy of what you pushed, so it doesn't have files that are only on your computer.

</details>

## Recap

- **GitLab builds and tests every push on a clean computer.** The instructions are in `.gitlab-ci.yml`.
- **Read the first error in the job log.** In the lab, the second problem was hidden behind the first.
- **Run the same commands on your own computer.** It's faster than waiting for a pipeline.
- **A failing test is information.** Find out whether the code or the test is wrong before you change either.

If you remember only one thing, remember to run the tests yourself before you push.

That's the last module. Keep using `git status`, test before you commit a merge, and ask for help early. You'll be surprised how soon
this feels normal.
