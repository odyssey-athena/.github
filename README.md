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
the same PR opens its issue here, writes `**Issue:** #N` (and `**Blocked by:** …` when it has blockers) at the end of the item, and lists
`Tracks #N` in the PR body. The PR that resolves it deletes the item and says `Closes #N`.
