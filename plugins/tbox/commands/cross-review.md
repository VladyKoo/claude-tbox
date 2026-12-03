---
description: Cross-review a GitHub PR — or, with no PR number, the current branch including uncommitted work — with Codex plus an independent Claude pass, inside a temporary worktree it removes afterwards; auto-posts the PR comment when a verified blocker/major finding survives (suppress with --no-post); --no-codex runs two Claude passes on different models instead
argument-hint: '[<pr-number-or-url>] [--wait] [--no-post] [--no-codex] [--codex-model <id>] [--claude-model fable|opus|sonnet] [extra focus text]'
allowed-tools: Read, Write, Glob, Grep, Agent, Bash(git:*), Bash(gh:*), Bash(node:*), Bash(ls:*), Bash(sort:*), Bash(tail:*), Bash(mktemp:*), Bash(tar:*), Bash(date:*), Bash(mkdir:*), Bash(ln:*)
---

Cross-review a GitHub PR — or the current branch, committed and uncommitted work
together — with Codex and with an independent Claude pass. The review always runs
in a temporary detached worktree that this command creates and removes; the
caller's checkout is never changed, so it can run from `main` or from a worktree
with work in progress.

Raw arguments: `$ARGUMENTS`

## Argument parsing

Two modes, chosen by the arguments:

- **PR mode**: the PR number is the first argument that is either a bare number or
  a GitHub PR URL (extract the trailing number from `.../pull/<n>`). Below, `<pr>`
  means the extracted PR number. Runs from any checkout of the repo.
- **Branch mode** (no PR number): the subject is the current branch — every commit
  since it left its base plus the staged, unstaged, and untracked changes in the
  current directory. Branch mode never auto-posts.

`--wait`, `--no-post`, `--no-codex`, `--codex-model <id>`, `--claude-model <name>`,
and any remaining text may appear in any order; the remaining text is extra review focus.
The token after `--codex-model` or `--claude-model` is its value, never focus text.
`--claude-model` must be one of `fable`, `opus`, `sonnet` — anything else: stop and
say so. `--no-codex` together with `--codex-model`: stop and say they conflict.

Codex always runs `adversarial-review`: it is deliberately biased toward finding
problems (high recall, more noise), and it is the only Codex verb that accepts a
prompt — the plain `review` verb rejects focus text, so it could not be pointed at
the context bundle.

## Model selection

Record which models actually ran — the digest, the draft, and the table headers
name the real reviewers, never the intended ones. The Codex model is the
`--codex-model` value, else `model` from `~/.codex/config.toml` (read it once in
4a); the companion's output does not print it.

| Reviewer | Model | Override |
|---|---|---|
| Claude subagent | `fable` | `--claude-model fable\|opus\|sonnet` |
| Codex | the default from `~/.codex/config.toml` (no `--model` passed) | `--codex-model <id>` |

**Fable unavailable → switch to `opus` automatically; never ask.** Runs are often
unattended, so a model failure must never wait on the user. Dispatch the Claude
subagent (4b) **before** launching Codex (4a), and check the dispatch result first.
If a subagent fails without producing review output because its model is
unavailable — the `Agent` call errors, or it returns a usage limit, rate limit, or
overloaded error — re-dispatch the same prompt once with `model: "opus"` (`sonnet`
if `opus` is the model that failed or already runs the other Claude pass), tell the
user in one line, and continue. If that re-dispatch also fails, do not ask: continue
with the reviewers that remain and label the run single-reviewer everywhere; if
none remain, run cleanup and stop with both errors. A subagent that ran and
returned findings — even thin ones — is a result, not a failure.

**`--no-codex` → two Claude passes from the start.** The user chose not to spend
Codex quota. Skip 4a entirely — do not resolve the Codex plugin path, do not check
that it is installed. In step 4 dispatch two 4b subagents in parallel with the same
prompt: the first on the model above, the second on a **different** one — `opus`
when the first is `fable` or `sonnet`, `sonnet` when it is `opus`. Fable-unavailable
handling applies to either dispatch as above. `--wait` has no effect. From here
on the run is the Claude-only fallback everywhere it is mentioned (step 5, digest,
draft, posting), with the reason `skipped (--no-codex)` in place of the quota
reason.

**Codex quota exhausted → second Claude pass.** Codex's usage limit is per account,
not per model, so another Codex model would fail the same way. When the companion
fails before any review output with a usage or rate limit (`usage_limit_exceeded`,
"rate limit", "limit reached", or a reset time), do not retry Codex. Dispatch a
second Claude subagent with the same 4b prompt on a **different** Claude model —
`opus` when the first pass is on `fable` or `sonnet`, `sonnet` when it is on
`opus` — and tell the user in one line, with the reset time if the error gave one.
The second subagent starts from a clean context, so the two passes stay
independent. If that second dispatch also fails, do not ask: continue with the
single Claude pass and label the run single-reviewer everywhere. Any other Codex
failure is reported, not worked around.

## The snapshot worktree

Both modes review a frozen **snapshot**: a detached worktree in a fresh temporary
directory outside the repo. Below, `<snap>` is its absolute path, used as a literal
string in every command — shell variables do not survive between Bash calls. Run
git against it with `git -C "<snap>"`; never `cd` into it.

- **Never touch the caller's checkout.** No checkout, switch, reset, stash, add, or
  commit in the current directory. Other worktrees for this repo may exist; never
  touch them either.
- **Every stop after the snapshot exists runs cleanup first** (step 6), including
  stops caused by errors.

## Constraints

- **Review only.** Do not fix anything, do not apply patches to the user's code, do
  not commit to any branch, do not push, do not approve or request changes. The one
  commit this command makes is the throwaway snapshot commit in step 2, on the
  snapshot's detached HEAD.
- **Posting is gated.** Step 7 drafts a comment; step 8 posts it automatically only
  in PR mode, when the mechanical severity rule there is met and `--no-post` was not
  passed. Outside that rule, posting requires the user to explicitly ask for it in a
  later message — drafting is not permission to post.
- Do not offer to implement the findings. Just report them.

## Step 1 — freeze the target

Run `git worktree prune` first: it drops registrations of snapshots whose directory
is gone. Leave any other `/cross-review.` worktree alone — it may belong to a
cross-review running in another session.

**PR mode:**

```bash
gh pr view <pr> --json number,url,state,title,headRefOid,baseRefName
git fetch origin refs/pull/<pr>/head
git rev-parse FETCH_HEAD
```

If the fetch fails, the PR number is probably wrong — stop and report it. `<head>` is
the FETCH_HEAD SHA. If it differs from `headRefOid`, the PR moved during the fetch:
continue the review, but step 8 holds instead of posting — say so in the digest.

**Branch mode:**

```bash
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
gh pr view --json number,url,state,headRefOid,baseRefName
```

Record `<commit>` (the HEAD SHA), `<branch>` (`detached` when empty), the counts of
staged, unstaged, and untracked files, and the branch's PR if `gh pr view` found one
with `state` `OPEN` — a closed or merged PR counts as none. The base is that PR's `baseRefName`; with no open PR it is the remote
default branch (`git symbolic-ref --short refs/remotes/origin/HEAD`, minus the
`origin/` prefix).

**Both:** `git fetch origin <base>`, so the baseline is current rather than whatever
this checkout last fetched. In branch mode, if `git rev-list --count
origin/<base>..HEAD` is 0 and the status is empty, there is nothing to review — stop
and say so.

**Report folder, now:** read `${CLAUDE_PLUGIN_ROOT}/skills/tbox-report/report-paths.md`,
resolve `<root>` and the subject, and `mkdir -p "<root>/<subject>/cross-review"` —
so a permission question comes before the review is paid for. A refusal switches
the root as that file's "When the write is refused" says; the run goes on.

## Step 2 — build the snapshot

```bash
mktemp -d "${TMPDIR:-/tmp}/cross-review.XXXXXX"
```

The printed path is `<snap>`. **PR mode:** `git worktree add --detach "<snap>" <head>`
— detached, because the PR branch may be checked out in another worktree.

**Branch mode:** `git worktree add --detach "<snap>" <commit>`. If the status in
step 1 was empty, the snapshot is complete and `<head>` is `<commit>`. Otherwise
replay the uncommitted work into it, from the current directory:

```bash
git diff HEAD --binary | git -C "<snap>" apply --index
git ls-files --others --exclude-standard -z | tar --null -T - -cf - | tar -xf - -C "<snap>"
```

(Skip the first line when only untracked files exist, the second when there are
none.) Then freeze it as one throwaway commit on the snapshot's detached HEAD — it
belongs to no branch and is never pushed:

```bash
git -C "<snap>" add -A
git -C "<snap>" -c user.name=cross-review -c user.email=cross-review@localhost -c commit.gpgsign=false commit --no-verify -q -m "cross-review snapshot: uncommitted changes"
git -C "<snap>" rev-parse HEAD
```

The printed SHA is `<head>`. If the replay fails, run cleanup and stop with the
error — never fall back to reviewing the caller's checkout.

From here both modes review the same thing: `origin/<base>...<head>` in `<snap>`.
Report `<head>` (short) and the snapshot path in one line. The user may keep editing
the caller's checkout; the review does not see those edits.

## Step 3 — read what the change claims to do, and build the context bundle

**PR mode**, and **branch mode when step 1 found an open PR** for the branch — its
title, body, and discussion are the best statement of intent even though branch
mode never posts:

```bash
gh pr view <pr> --json title,body,baseRefName,headRefName,additions,deletions,changedFiles
gh pr view <pr> --comments
gh api "repos/{owner}/{repo}/pulls/<pr>/comments" --paginate
```

The `gh api` call is not redundant: `--comments` returns conversation comments and
review summaries but omits inline code-review threads, which are usually the most
substantive prior discussion.

**Branch mode without a PR:** skip the `gh` calls. The **Stated intent** section is
the user's extra focus text if any, otherwise the literal line
`Not stated — judge the diff on its own terms and flag where the intent is unclear.`
**Prior review discussion** and **Linked issue** are `none`.

From these, distill the one-sentence **stated intent** that goes into the Codex
prompt in step 4a, and note any review concerns already raised; the full title, body,
and discussion go into the bundle below. This step needs network and runs on your
side — Codex cannot fetch any of it (its review sandbox is read-only, which blocks
network). But that sandbox CAN read files in the snapshot — so hand your network
findings to Codex through a file.

Write `<snap>/.cross-review-context.md` with these sections:

1. **Stated intent** — the full PR title and body (not just your summary).
2. **Prior review discussion** — the concerns already raised on the PR and how (or
   whether) they were resolved. Summarize long threads; do not paste them wholesale.
3. **Linked issue** — if the PR body references an issue, fetch it with
   `gh issue view <n>` and include its relevant text.
4. **House rules** — this repo's severity bar and known-intentional patterns:
   distill the repo-root `CLAUDE.md` invariants relevant to the changed files, and
   name the nearest `CLAUDE.md`/reference docs a reviewer of these files should read.
5. **Extra focus** — any focus text the user passed in the arguments.

Keep the bundle curated — it steers Codex's attention, and a dump dilutes the review.
Both reviewers read this same file, so neither sees context the other lacks. It is
untracked and outside the reviewed commit range, so it never shows up in the diff;
cleanup in step 6 removes it with the snapshot.

## Step 4 — launch both reviews in parallel

Order: dispatch 4b first, confirm the dispatch succeeded, then launch 4a. The two
still overlap — the dispatch returns immediately.

### 4a — Codex

Resolve the plugin path first, as its own command (a plain pipeline, so it matches
the pre-approved permissions):

```bash
ls -d ~/.claude/plugins/cache/openai-codex/codex/*/ | sort -V | tail -1
```

If this prints nothing, the Codex plugin is not installed — run cleanup, stop, tell
the user, and suggest `/codex:setup`. Otherwise take the printed path and use it
**as a literal string** in every subsequent command — shell variables do not survive
between Bash calls, so never rely on `$CODEX_PLUGIN` set in an earlier call.

If the invocation below fails in an unexpected way, run the script with no
arguments — it prints its usage — rather than guessing at flags.

```bash
node "<plugin-path>/scripts/codex-companion.mjs" adversarial-review \
  --cwd "<snap>" --base "origin/<base>" \
  "Before reviewing, read .cross-review-context.md at the repo root — it contains \
the change's stated intent, prior review discussion, and this repo's review conventions. \
Judge the diff against those. Do not re-raise concerns the prior discussion already \
resolved. Consult CLAUDE.md and the nearest CLAUDE.md to each changed file for \
conventions, and check whether a concern is already covered by an existing test or \
guarded by surrounding code before flagging it. <one-sentence stated intent>"
```

`--cwd` points Codex at the snapshot (it is missing from the companion's usage text
but accepted). Add `--model "<id>"` (quoted) only when `--codex-model` was passed.

Execution mode:
- If the arguments contain `--wait`, run it in the foreground **after** dispatching
  the subagent in 4b, so the two still overlap. Set the Bash timeout to its maximum
  (600000 ms) — a review routinely outlives the default timeout, and a killed
  foreground run wastes the whole pass.
- Otherwise run the same foreground invocation through
  `Bash(..., run_in_background: true)` and tell the user it started. The harness
  re-invokes you when it exits and that job's stdout **is** the review — do not
  poll, and do not call `result` on the happy path.

Never pass the companion's own `--background` flag. It returns a job id immediately
and exits, so the Bash job completes in a second with no review in it. `result` and
`status` are fallbacks for exactly that case — if the stdout comes back as a job id,
fetch the review with `node "<plugin-path>/scripts/codex-companion.mjs" result --cwd "<snap>"`
(job state is kept per directory, so `--cwd` is required here too).

The context bundle plus the focus text is how Codex judges the diff against what it
claims to do — and against this repo's actual conventions — not just against itself.

### 4b — independent Claude pass, as a subagent

Do NOT review the diff in this context: by now you have read the PR discussion and
will soon see Codex's output, so a pass done here is not independent. Dispatch a
`general-purpose` subagent instead, with `model` set per Model selection — it
starts with a clean context and, running in the background, finishes without ever
seeing Codex's findings.

Send it a prompt with exactly this information and nothing more:

- The snapshot path `<snap>`, the head SHA, and the base ref, with the instruction
  to review `git -C "<snap>" diff origin/<base>...HEAD` and to read files from
  `<snap>`, never from the caller's checkout.
- The path `<snap>/.cross-review-context.md`, to be read first — the same context
  Codex gets, so the two passes differ in judgment, not in information.
- Ground rules: **read-only** — no edits, no commits, no checkouts, no staging or
  stashing, no network, and do not invoke anything under `~/.claude/plugins` (that
  is the other reviewer).
- Required output: a list of findings, each with `file:line`, severity
  (blocker/major/minor/nit), a one-paragraph description, and the concrete failure
  case — plus a list of PR claims it verified as holding. If the diff is clean, say
  so plainly. Its final message is raw review data, not prose for the user.

## Step 5 — collect both results

Wait for both reviewers to complete — the Codex run and the subagent, or, when
Codex failed on quota or `--no-codex` was passed, the two subagents (their completion notifications arrive on
their own — do not busy-poll either one). Do not read
either result until both are in hand, and form no conclusions of your own in the
meantime — in this command your role is synthesis and verification, not a third
review.

## Step 6 — report

### Do the full synthesis; print almost none of it

Read both results in full, reconcile them, and verify the contested calls against
the code in `<snap>` — not the caller's checkout, which may differ. Cite paths
relative to the repo root. That analysis is the substance of this command — but it belongs in the
**step 7 draft file**, not in the session. The terminal gets a scannable digest;
the draft carries the long form. Never paste either reviewer's output verbatim into
the session: the draft preserves every finding, so nothing is lost by not printing
it twice.

**Dismissals require evidence, not opinion.** Before calling either reviewer's
finding "not an issue" or "not worth fixing", verify it against the code: read the
actual path the finding describes and cite the specific guard, caller contract, or
existing test (`file:line`) that makes the failure impossible or the concern already
covered. "Seems unlikely" or "in practice this won't happen" without a citation is
not a dismissal — if you cannot produce the evidence, downgrade your position to
"unverified, leaning disagree" and say so. The same bar applies in reverse: do not
confirm a finding you have not traced yourself.

Disagreement is the point of this command. Do not smooth it over, do not average the
two opinions, and do not drop a finding just because you disagree with it — every
finding either reviewer raised survives into the draft with its original severity.

### Cleanup — after synthesis, and on any earlier stop

Synthesis reads code from the snapshot, so remove it only once verification is done
— and immediately on any stop after step 2. Check what the snapshot holds:

```bash
git -C "<snap>" status --porcelain --untracked-files=all
```

If the output is empty or exactly `?? .cross-review-context.md`, remove it with
`git worktree remove --force "<snap>"` — the force is only for that one untracked
file. Anything else means something wrote into the snapshot: do not force; leave it,
and report its path and the unexpected entries in the digest.

### The session digest

Print exactly these five things and nothing else. No verbatim reviewer output, no
per-finding prose, no claims-verified list, no fenced copy of the draft.

1. **Context line** — PR mode: `<short-sha>` vs `<baseRef>`, `+/−` and file count.
   Branch mode: `branch <branch> at <short-sha> vs <baseRef>`, the commit count, and
   the staged/unstaged/untracked counts folded into the snapshot. Both: the reviewers that actually ran, e.g.
   `Codex gpt-6-sol + Claude fable`, `Codex unavailable (quota, resets <time>)
   — Claude fable + Claude opus`, or `Codex skipped (--no-codex) — Claude fable +
   Claude opus`.
2. **Bottom line** — one or two sentences: does anything block merge, and what is
   the single most important thing to act on.
3. **Findings table** — one row per finding, agreed findings first:

   | # | Finding | Codex | Claude | Verdict |
   |---|---------|-------|--------|---------|

   In the Claude-only fallback the columns are the two Claude models instead.
   Short title, each reviewer's severity (`—` if they missed it), short-phrase
   verdict. This table is the digest's payload — a user should scan it and know
   what happened without opening anything.
4. **Disagreements** — one line each, only where the reviewers conflict or where you
   overrode a severity, naming which call is right. If they agreed throughout, say
   "no disagreements" and move on.
5. **Snapshot** — `reviewed <short-head> in a temporary worktree, removed`, or its
   path and the unexpected entries when cleanup refused. One line.

If both reviewers came back clean, say so in two sentences and skip the table.

## Step 7 — write the review draft

Read `${CLAUDE_PLUGIN_ROOT}/skills/tbox-report/report-paths.md` and follow it
exactly: command `cross-review`, subject `pr-<pr>` (PR mode, or branch mode with an
open PR) or `branch-<branch>`, short SHA `<head>`. Write the draft to
`<dir>/<run-id>.md`, then point the `latest.md` links at it as the rule says. It
survives the session and reboots, so it can be posted, re-read after fixes, or
picked up by another session without regenerating it.

**Do not print the draft.** It is long by design — full finding sections, failure
cases, and the claims-verified list — and echoing it into the session is exactly the
bulk the step 6 digest exists to avoid. The user reads it in the file, or on the PR
once it is posted. Write it, then decide posting in step 8.

Start the draft file with an HTML comment recording exactly what was reviewed, so a
later "post it" can be staleness-checked:

```markdown
<!-- cross-review: pr=<pr> head=<full-40-char-sha> base=<baseRefName> -->
```

In branch mode the header is instead:

```markdown
<!-- cross-review: branch=<branch> head=<snapshot-sha> commit=<commit-sha> base=<base> uncommitted=<yes|no> pr=<pr|none> -->
```

`head` is the reviewed snapshot; `commit` is the caller's HEAD it was built on. They
are equal when `uncommitted=no`. All SHAs are full 40-character — earlier steps
reported only the short form.

Draft shape — this is the long-form artifact, and it is read by people who did not
run the review, so it carries the full reasoning the session digest omitted.
Optimize for scannability, not brevity: a reader should get the verdict in ten
seconds from the table and be able to jump straight to any finding's detail.

```markdown
# Cross-review: Codex + Claude

Reviewed `<short-sha>` against `<baseRef>` (<+/-, files>). Two independent passes —
OpenAI Codex `<codex-model>` (adversarial) and Claude `<claude-model>` — with
disagreements surfaced rather than merged.
<!-- Claude-only fallback: intro becomes "OpenAI Codex was unavailable (<reason>);
(with --no-codex: "OpenAI Codex was skipped (--no-codex);")
two independent Claude passes — `<model A>` and `<model B>` — with disagreements
surfaced rather than merged." Then replace EVERY "Codex" / "Claude" label in the
draft — the H1, the bottom line, the table columns, the "Codex only / Claude only"
section suffixes, the "Claude's read:" label, and both footers (drop "+ OpenAI
Codex") — with the two model names, e.g. "Claude fable" / "Claude opus". -->
<!-- branch mode with uncommitted work: "Reviewed branch `<branch>` at `<short-commit>`
plus uncommitted changes (<n> staged, <n> unstaged, <n> untracked files) against
`<baseRef>`." — keep the rest of the sentence. -->
<!-- branch mode without a PR: rename "Claims verified as holding" to "Intent
verified as holding", or omit it when no intent was stated. -->
<!-- branch mode with uncommitted work: replace the last line with
"🤖 Cross-review by Claude Code + OpenAI Codex — includes uncommitted changes, not posted." -->

**Bottom line:** <Codex's verdict> vs. <Claude's verdict>, in one or two sentences —
what (if anything) must change before merge, and what is merely worth doing.

| # | Finding | Codex | Claude | Verdict |
|---|---------|-------|--------|---------|
| 1 | <short title> | high | agrees | **fix before merge** |
| 2 | <short title> | high | disagrees | <one-phrase resolution> |

---

### 1. <Finding title as a sentence> — both reviewers / Codex only / Claude only

📍 `path/to/file.ts:42`

One short paragraph: what the issue is.

**Failure case:** the concrete sequence that goes wrong (or **Mechanism:** /
**Claude's read:** when the section is about a disagreement).

**Fix (cheap/involved):** the concrete change that resolves it.

### 2. <Next finding — same structure>

...

---

### Not blocking

- `path/to/file.ts:99` — minor note, nit, or a follow-up that depends on a fix above.

### Claims verified as holding

- One bullet per PR claim that was independently checked and held up.

---
🤖 Cross-review by [Claude Code](https://claude.com/claude-code) + OpenAI Codex
```

Rules for the draft:
- Every finding cites `file:line`. No vague "consider refactoring the handler".
- **Readability over density.** One `###` section per finding, numbered to match the
  summary table. Inside a section use short labeled paragraphs (**Failure case:**,
  **Mechanism:**, **Claude's read:**, **Fix:**) — never a single multi-clause bullet
  that packs the claim, the rebuttal, the severity call, and the fix into one sentence.
- Order the table and sections by confidence: agreed findings first — those are the
  ones worth acting on.
- Disagreements stay visible: keep each reviewer's original severity in the table,
  state the opposing read in the section body, and give a one-phrase resolution in the
  Verdict column. Do not average the two opinions.
- Omit any section that is empty (including the table if there are ≤1 findings).
  Do not pad.
- If both reviewers came back clean, say so in two sentences and skip the sections.
- Attribute honestly. Do not present a Codex finding as Claude's, or vice versa.
- No praise padding, no "great work overall" preamble.

## Step 8 — post or hold

**Branch mode always holds**, even when the branch has an open PR. Skip the rule
below, close with the one-line "Draft saved" form, and never suggest committing,
pushing, or opening a PR to make the draft postable.

Posting is decided by a mechanical rule, not by taste. **Auto-post** the draft iff
all of these hold:

- `--no-post` was NOT in the arguments;
- at least one finding survived step 6 synthesis at **blocker or major** severity;
- that finding is either one **both reviewers raised**, or one **you confirmed
  against the code** in step 6 (with the `file:line` evidence the dismissal rule
  demands). A major raised by a single reviewer that you could not verify does not
  qualify — adversarial mode is deliberately noisy, and an unverified solo major is
  exactly its noise profile.

Everything below the bar — clean runs, minor/nit-only runs, unverified solo
majors — is **held**: the draft stays in the file and posting waits for an explicit
instruction.

**If posting:** run `gh pr comment <pr> --body-file <path>`. No staleness check is
needed — the review just ran against the current head. Then close with exactly these
two lines, the last thing in your reply, immediately after the step 6 digest:

> Posted to PR #<pr>: <comment-url>
> Draft saved to `<path>`

**If holding:** close with exactly this one line instead:

> Draft saved to `<path>`

In both cases `<path>` is the **full absolute path** of `<dir>/<run-id>.md`. Never
abbreviate it with `...`, never shorten the repo prefix, never substitute `~`. The digest is
terse everywhere else, but this path is the one thing the user copies into a shell
or an editor — a truncated path is unusable.

Nothing follows those lines. When holding, do not explain why the threshold was not
met beyond one short clause if it would otherwise be surprising, do not spell out
the posting command, and do not ask a yes/no question that could be read as
auto-posting on a bare "yes" — wait for an explicit instruction to post.

## When the user later says to post a held draft

This runs only on an explicit instruction in a later message — never as a retry of
the step 8 decision. The draft is the file the user names, else the one this
session saved, else `<subject>/cross-review/latest.md` per
`${CLAUDE_PLUGIN_ROOT}/skills/tbox-report/report-paths.md` — `<subject>` is the PR
the user names, else the current branch's PR (`gh pr view --json number`); with
no PR there is nothing to post to, so say so.

1. Read the `<!-- cross-review: ... -->` header from the draft file. A branch-mode
   draft is postable only when it records `uncommitted=no` and a `pr` number; take
   `<pr>` from there. With `uncommitted=yes` it reviewed code that is not on the PR —
   do not post; offer to run `/tbox:cross-review <pr>` once the work is pushed. With
   `pr=none` there is nothing to post to; say so.
2. Check the PR hasn't moved since the review:
   ```bash
   gh pr view <pr> --json headRefOid
   ```
3. If `headRefOid` still equals the recorded `head` SHA, post with
   `gh pr comment <pr> --body-file <path>`.
4. If it differs, do NOT post. Tell the user the PR has new commits since the review
   (show both SHAs) and offer either to re-run the cross-review against the new head,
   or — only if they explicitly insist — to post the stale draft with a first line
   noting which commit it reviewed.
