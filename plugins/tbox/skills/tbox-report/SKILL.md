---
name: tbox-report
description: Find and read a saved report of a tbox (toolbox) command — cross-review, cross-review-n, openspec-review, audit-review — from any session in this repo; with no PR named, the current branch's PR, or the branch itself when it has none. Use when the user asks for an existing tbox report rather than a new review, in Russian or English, e.g. "tbox cross-review отчёт", "возьми tbox отчёт", "tbox cross-review отчёт по PR 3143", "tbox openspec-review отчёт по add-sub-orgs", "tbox cross-review report", "tbox report for PR 3143", "previous tbox cross-review run".
allowed-tools: Read, Glob, Bash(git rev-parse:*), Bash(git branch:*), Bash(ls:*), Bash(gh pr view:*)
---

Find a report written by a tbox command and read it. Read-only: never write,
move, or delete anything under the reports root, and never start a new review.

Read `report-paths.md` in this skill's directory first — it is the path rule the
commands write by. Resolve `<root>` from the current directory as it says.

## Which subject

- **Named:** a PR number or `.../pull/<n>` URL → `pr-<n>`; a branch →
  `branch-<branch>` with `/` → `-`; a change id → `change-<id>`.
- **Not named — the current branch (the default).** Never ask for a PR number:

  ```bash
  git branch --show-current
  gh pr view --json number,state,url
  ```

  Candidates are `pr-<n>` for the branch's PR, whatever its state, and
  `branch-<branch>` — a branch reviewed before its PR existed has reports in
  both. Of those that exist, use the one whose link (below) was set last and name
  the PR or branch you used. On a detached HEAD the only candidate is
  `branch-detached`. When no candidate exists, say so (see Nothing there) — do
  not fall back to another PR.
- **`openspec-review` with no change id:** the newest of
  `<root>/change-*/openspec-review/latest.md`; name the change.

## Which link

- No command named ("tbox отчёт", "tbox report"): `<root>/<subject>/latest.md`.
- A command named: `<root>/<subject>/<command>/latest.md`. "audit" means
  `audit-review`; "cross-review" means `cross-review` only, not
  `cross-review-n`.

To compare candidates, `ls -lt` the links themselves: the first listed was set
last, and the listing shows each one's target.

## Latest run

Read the chosen `latest.md` in full. Before its content, give one line: the
absolute path of the run file the link points to. If its header says
`uncommitted=yes`, add that it reviewed work that was not on the PR.

## A specific run

When the user asks for anything other than the latest — "не последний", "the
previous one", "from yesterday", "for sha bc44f61", "all runs" — list the runs:
every `<run-id>.md` in the command folder (every command folder of the subject
when no command was named) except `latest.md`, newest first, one line each with
command, time, short SHA, and whether a `<run-id>/` folder of raw files sits
beside it. If the request names exactly one run (the previous one, a SHA, a date
with a single run), Read it; otherwise show the list and ask which.

## Nothing there

If no candidate link exists, say plainly that there is no report, give every
absolute path you looked in, and list the subject folders that do exist under
`<root>` (or say there are no tbox reports in this repo). Do not search the
scratchpad or other places, and do not offer to run the review unless asked.
