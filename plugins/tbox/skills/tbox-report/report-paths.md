# Where tbox reports live

The one path rule for every tbox command that writes a report (`cross-review`,
`cross-review-n`, `openspec-review`, `audit-review`) and for the `tbox-report`
skill that finds them. Change it here, nowhere else.

## Root

```bash
git rev-parse --path-format=absolute --git-common-dir
```

Run it in the caller's checkout of the reviewed repository — never via
`git -C "<snap>"`, and never write a report inside a snapshot worktree, which is
removed. `<root>` is the printed path plus `/tbox`, used as a literal string
(shell variables do not survive between Bash calls). It is shared by every
worktree of the clone, never committed, and survives reboots.

## Subject first, then command

`<dir>` = `<root>/<subject>/<command>`. One `<subject>` folder holds every
command's reports about the same thing:

| Command | `<subject>` |
|---|---|
| `cross-review`, `cross-review-n` | `pr-<N>` when the run has a PR — PR mode, or branch mode that found an open PR; otherwise `branch-<branch>` with every `/` replaced by `-` (`branch-detached` on a detached HEAD) |
| `audit-review` | `pr-<N>` in PR mode. File mode: when the audited file lies under `<root>/<subj>/`, that `<subj>`; otherwise `file-<basename without .md>` |
| `openspec-review` | `change-<change-id>` |

## One file per run

Fix the run id once per run, before the run's first write, and reuse it:

```bash
date -u +%Y-%m-%dT%H%MZ
```

`<run-id>` = that stamp + `-` + the short reviewed SHA, e.g.
`2026-12-03T1205Z-bc44f61`. If `<dir>/<run-id>.md` or `<dir>/<run-id>/` already
exists, append `-2`, `-3`, … Names sort by time, except that a `-<n>` run is newer
than the same name without the suffix (plain `sort` puts it first).

- The report is `<dir>/<run-id>.md` — the path in the command's closing
  "saved to" line.
- Other files of the same run (cross-review-n's per-cycle raw files) go in
  `<dir>/<run-id>/`.
- `mkdir -p` the folder before the first write into it.

## latest.md links

Once the report is written in full, point two relative symlinks at it:

```bash
ln -sfn "<run-id>.md" "<dir>/latest.md"
ln -sfn "<command>/<run-id>.md" "<root>/<subject>/latest.md"
```

`<dir>/latest.md` is this command's newest run for the subject;
`<root>/<subject>/latest.md` is the newest run of any command for it. Both are
set when a run finishes, so "newest" means the last to finish.

**Never write to a `latest.md`** — Write follows the link and would overwrite the
run it points to. Only `ln -sfn` touches them.

## When the write is refused

Claude Code treats every path under `.git` as a sensitive file: outside auto mode
it asks before each `mkdir` and Write there, and headless runs refuse them. So
`mkdir -p "<dir>"` at the start of the run, where the command says to — the
question then comes before the review is paid for, not after it.

If a `mkdir` or Write under `<root>` is refused, use `<scratchpad>/tbox` as
`<root>` for the rest of the run — same layout, same links — and, just before the
closing line, tell the user in one line that the report is in the scratchpad
because the write to `.git` was refused. Files the run already wrote stay where
they landed. Never lose a finished report and never stop the run over this.

**Nothing is ever deleted.** No command removes or overwrites an earlier run, its
folder, or a subject folder; only the links move.

## Example

```
.git/tbox/
  pr-3143/latest.md                     -> audit-review/2026-12-03T1630Z-bc44f61.md
  pr-3143/cross-review/2026-12-02T0931Z-a1b2c3d.md
  pr-3143/cross-review/2026-12-03T1205Z-bc44f61.md
  pr-3143/cross-review/latest.md        -> 2026-12-03T1205Z-bc44f61.md
  pr-3143/cross-review-n/2026-12-03T1500Z-bc44f61.md        # combined report
  pr-3143/cross-review-n/2026-12-03T1500Z-bc44f61/cycle-1-codex.md
  pr-3143/cross-review-n/latest.md      -> 2026-12-03T1500Z-bc44f61.md
  pr-3143/audit-review/2026-12-03T1630Z-bc44f61.md
  pr-3143/audit-review/latest.md        -> 2026-12-03T1630Z-bc44f61.md
  branch-feat-sub-orgs/latest.md        -> cross-review/2026-12-03T1410Z-9e8f7a6.md
  branch-feat-sub-orgs/cross-review/2026-12-03T1410Z-9e8f7a6.md
  branch-feat-sub-orgs/cross-review/latest.md -> 2026-12-03T1410Z-9e8f7a6.md
  change-add-sub-orgs/latest.md         -> openspec-review/2026-12-01T0800Z-77aa001.md
  change-add-sub-orgs/openspec-review/2026-12-01T0800Z-77aa001.md
  change-add-sub-orgs/openspec-review/latest.md -> 2026-12-01T0800Z-77aa001.md
```
