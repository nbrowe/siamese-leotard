# railcar

A hands-on Git and GitLab course for engineers moving from IBM Rational
Synergy. It runs on a network with no internet access.

| If you're | Start with |
|---|---|
| Taking the course | [The welcome page](course/index.md) |
| Teaching it | [INSTRUCTORS.md](INSTRUCTORS.md) |
| Setting it up on a GitLab server | [IMPLEMENTER.md](IMPLEMENTER.md) |
| Editing it | The rest of this page |

You can read the course here in GitLab, or on the course website, which adds
animations.

## Edit a page

Each page is one Markdown file in `course/`. After you merge a change to `main`, the
pipeline updates the website. To add a page, also add its file name to `PAGES` at the
top of `build.py`.

A few kinds of Markdown look different in GitLab and on the website. The build stops
and tells you if you use one:

- Put a blank line before a list.
- Indent nested lists, and extra paragraphs inside lists, by 4 spaces.
- Don't indent code blocks or put them inside lists.
- Put a blank line after `</summary>` in a `<details>` block.

Put images in `site/images/`, and add them to a page like this:

```markdown
![What the picture shows](../site/images/example.png)
```

## Edit an animation

Each animation is a list of steps in `site/demos/`. The step format is explained at
the top of `site/demos.js`. To place an animation on a page, use its file name:

```markdown
<!-- demo: edit-commit-push -->
```

## Build the website

You need Python 3 and the `python3-markdown` package.

```bash
python3 build.py
```

Then open `public/index.html` in a browser.

## Add or change a lab

Each lab is a folder in `labs/` with four files:

| File | What it does |
|---|---|
| `README.md` | Tells the engineer what to do |
| `start.sh` | Sets up the problem |
| `check.sh` | Succeeds when the problem is solved |
| `solve.sh` | Solves it, for instructors and tests |

If a course page already teaches the lab's commands, write the README as a goal for the engineer to work
out. Put two or three hints, then the full steps, in `<details>` blocks, from gentlest to most specific,
and end with a short section on why it mattered. `labs/upstream-conflict/README.md` is an example. Keep
walkthroughs for `first-push`, for tools the course introduces only in the lab, and for anything that
rewrites history.

Before `start.sh` runs, `labs/lab` creates a practice server and two clones of it: `work`
for the engineer, and `dana` for a pretend coworker. The tests find new labs by themselves.

## Run the tests

Labs are skipped if the tool they need isn't installed. Some things need a person to check,
and they're listed in [tests/manual-checks.md](tests/manual-checks.md).

```bash
tests/test-build.sh
tests/test-labs.sh
```
