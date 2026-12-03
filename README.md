# railcar

A hands-on Git and GitLab course for engineers moving from IBM Rational
Synergy. It runs on a network with no internet access.

The course is under construction. All five modules are ready.

## Take the course

Start with [the welcome page](course/index.md). You can read the course here in
GitLab, or on the course website, which adds animations.

## Edit a page

Each page is one Markdown file in `course/`. After you merge a change to `main`, the
pipeline updates the website. To add a page, also add its file name to `PAGES` at the
top of `build.py`.

A few kinds of Markdown look different in GitLab and on the website. The build stops
and tells you if you use one:

- Put a blank line before a list.
- Indent nested lists, and extra paragraphs inside lists, by 4 spaces.
- Don't indent code blocks or put them inside lists.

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

## Set up the practice project

Module 3 onward uses a GitLab project called `switchyard`. This command creates it in a
new folder and tells you how to push it:

```bash
./labs/make-switchyard.sh ~/switchyard
```

## Run the tests

Labs that need `gprbuild` are skipped if it isn't installed.

```bash
tests/test-build.sh
tests/test-labs.sh
```
