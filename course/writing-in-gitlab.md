# Writing in GitLab

GitLab uses Markdown for comments, issues, merge requests, and any file whose name ends in `.md`. Some of it works only in GitLab, so read
this page there instead of on the course website. To see how something was written, select **Display source** above this page.

## Alerts

Use these sparingly, so that people notice them:

> [!note]
> Something useful to know.

> [!warning]
> Something that could cause a problem.

## Task lists

In a merge request or an issue, people can select the boxes:

- [x] Write the change
- [x] Run the tests
- [ ] Update the manual

## Diagrams

GitLab draws a diagram from text in a `mermaid` block:

```mermaid
graph LR
  A[Your branch] --> B[Merge request]
  B --> C[Pipeline]
  C --> D[Review]
  D --> E[main]
```

## Links to your work

Type these anywhere, and GitLab turns them into links:

| Type | To link to |
|---|---|
| `#12` | Issue 12 |
| `!34` | Merge request 34 |
| `@dana` | A person, who gets a notification |
| A commit's ID | That commit |

If a merge request's description says `Closes #12`, GitLab closes the issue when the request is merged.

## Suggestions

When you review code, you can propose the exact change. The author can accept it by selecting a button. Comment on a line in a merge request, then
select **Insert suggestion** in the toolbar, or type this yourself:

````markdown
```suggestion:-0+0
   Max_Speed : constant Integer := 100;
```
````

## Long details

Hide something long, such as a log, so that it doesn't fill the page:

<details>
<summary>Show the log</summary>

```text
FAIL: dry track: expected 20, but got 30
```

</details>
