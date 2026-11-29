# odyssey-athena/.github

Org-wide defaults for the odyssey-athena repositories. A repository that has no
`.github/ISSUE_TEMPLATE/` of its own uses the issue forms here.

## Issue forms

| Form | Label | Use |
| --- | --- | --- |
| Gap | `type: gap` | A known shortcoming accepted for now. Also recorded in the repo's `.context/gaps.md`. |
| Todo | `type: todo` | Agreed work not yet done. Also recorded in the repo's `.context/todos.md`. |
| Bug | `type: bug` | Something is broken. |

Every form has **Context**, **Problem**, **Evidence** and **Dependencies** sections, and an optional
**Proposed direction**. Dependencies lists the issues this one is blocked by (or `None`); each is also
set as a GitHub "blocked by" relationship. Gap and todo forms also ask for the matching `.context` item.
Issues filed with `gh issue create` skip the form, so their body uses the same
`### Context`, `### Problem`, `### Evidence`, `### Proposed direction`,
`### Dependencies` and `### .context item` headings.

## Labels

Every issue gets one type label and one priority label. Labels are per repository, so
they are created in each one.

| Label | Meaning |
| --- | --- |
| `type: gap` | Known shortcoming accepted for now |
| `type: todo` | Agreed work not yet done |
| `type: bug` | Something is broken |
| `priority: P0` | Broken or blocking now |
| `priority: P1` | Next up |
| `priority: P2` | Planned |
| `priority: P3` | Someday |

## The .context rule

Whenever a PR records a gap or todo in a repo's `.context/gaps.md` or `.context/todos.md`,
the same PR opens its issue in that repository (or reuses a matching open one), writes `**Issue:** #N`
(and `**Blocked by:** …` when it has blockers) at the end of the item, and lists the issue in the PR
body: `Opens #N` for an issue the PR created, `Tracks #N` for a reused one. The PR that resolves an item
deletes it and says `Closes #N`; `dev` is the default branch, so merging into `dev` closes the issue.

## Workflows

`close-opened-issues.yml` (reusable): when a PR closes without merging, it closes each same-repo issue
the PR body lists as `Opens #N` (or `Opens #1, #2`) as "not planned", with a comment naming the PR.
`Tracks #N` issues are left alone. Each repository enables it with a caller in `.github/workflows/`:

```yaml
name: Close issues opened by an unmerged PR
on:
  pull_request:
    types: [closed]
permissions:
  issues: write
jobs:
  close:
    uses: odyssey-athena/.github/.github/workflows/close-opened-issues.yml@main
```

It needs Actions allowed in the org settings. A run takes seconds (billed as one minute against
the free plan's 2,000 monthly private-repo minutes); merged PRs skip the job.
