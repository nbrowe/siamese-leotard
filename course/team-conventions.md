# Team conventions

Git lets you work in almost any way you like, which is why teams agree on a few rules. This page is a template. Your team fills in the last column, and
the suggestions are a place to start.

If a row still says **Decide**, ask your team lead.

## Branches

| Question | Suggestion | Our rule |
|---|---|---|
| What do we call our branches? | A short description with hyphens, such as `show-pump-units` | **Decide** |
| Do names include an issue or Jira number? | Yes, if you have one, such as `PUMP-42-show-units` | **Decide** |
| How long can a branch live? | A few days. Merge `main` into it if it lasts longer. | **Decide** |
| Who deletes a branch after it's merged? | GitLab does, using the checkbox on the merge request | **Decide** |

## Commits

| Question | Suggestion | Our rule |
|---|---|---|
| How do we write messages? | Say what the commit does, such as "Limit pump speed". Add the reason below if it isn't obvious. | **Decide** |
| How big is a commit? | One change that builds and passes its tests | **Decide** |
| Merge or rebase? | Merge. Rebase only commits that you haven't pushed. | **Decide** |

## Merge requests

| Question | Suggestion | Our rule |
|---|---|---|
| How many approvals do we need? | One, and a code owner for the files they look after | **Decide** |
| Who merges? | The author, after it's approved and the pipeline passes | **Decide** |
| How soon should people review? | Within one working day | **Decide** |
| Do we squash commits? | Only if the separate commits aren't useful | **Decide** |

## Releases

| Question | Suggestion | Our rule |
|---|---|---|
| What do we call release tags? | `v` and a version number, such as `v1.2.0` | **Decide** |
| Who creates them? | Maintainers. Protect `v*` tags so that nobody else can. | **Decide** |
| How do we fix an old release? | Make a branch from its tag | **Decide** |

## Tracking work

| Question | Suggestion | Our rule |
|---|---|---|
| Where are our tasks? | Jira, if your project uses it. Otherwise, GitLab issues. | **Decide** |
| Where do we log time? | Jira, if your project uses it. Otherwise, GitLab's `/spend`. | **Decide** |
