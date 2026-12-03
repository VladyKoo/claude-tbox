---
description: Run cross-review N times with rotating focus lenses over a PR — or, with no PR number, the current branch including uncommitted work — inside one temporary worktree, then combine all cycles into one vote-counted verdict; auto-posts when a blocker/major finding has ≥2 votes or is verified (suppress with --no-post); --no-codex runs two Claude passes per cycle instead
argument-hint: '[<pr-number-or-url>] [cycles=3] [--no-post] [--no-codex] [--codex-model <id>] [--claude-model fable|opus|sonnet] [extra focus text]'
allowed-tools: Read, Write, Glob, Grep, Agent, Bash(git:*), Bash(gh:*), Bash(node:*), Bash(ls:*), Bash(sort:*), Bash(tail:*), Bash(mktemp:*), Bash(tar:*), Bash(date:*), Bash(mkdir:*), Bash(ln:*)
---

Run the `/tbox:cross-review` procedure multiple times over the same PR — or, with no
PR number, the same snapshot of the current branch — each cycle with a different review
lens, then merge every cycle's findings into a single vote-counted report. Built
for huge changes where one pass has too much surface to cover reliably.

**This command reuses the base procedure.** Read
`${CLAUDE_PLUGIN_ROOT}/commands/cross-review.md` now — its steps, constraints, and calling
contracts (Codex invocation, subagent prompt shape, draft format) all apply
here except where this file explicitly overrides them. Do not re-derive that
mechanics from memory.

Raw arguments: `$ARGUMENTS`

## Argument parsing

Same as the base command, including its PR-vs-branch mode choice, plus: the
first bare number that is **not** the PR number (and is ≤ 10) is the cycle
count — in branch mode there is no PR number, so the first bare number ≤ 10 is
the cycle count. Default is **3**; hard cap 5 — more than that is cost without
coverage. Extra focus text, `--no-codex`, `--codex-model`, and `--claude-model` pass
through to every cycle; `--no-post` applies to the Post-or-hold step at the end. `--wait` is
meaningless here (cycles are always sequential with Codex in the foreground) —
ignore it if present.

Reports follow `${CLAUDE_PLUGIN_ROOT}/skills/tbox-report/report-paths.md` with
command `cross-review-n` and the base command's subject (`pr-<pr>` or
`branch-<branch>`). Read it now; `<dir>` and `<run-id>` below are its terms.

## Inherited constraints — restated because they matter more here

- Review only; never fix anything. Posting is gated: only via the
  Post-or-hold rule at the end of this file (which adapts the base command's
  step 8 to vote counts), never anywhere else in the run.
- Never touch the caller's checkout or other worktrees; all cycles review the one
  snapshot built in Setup.
- **Cycle independence is the whole point.** No cycle's reviewers may see any
  earlier cycle's findings. The Claude pass is always a fresh subagent; the
  main session must not paste earlier results into any prompt.
- **The main session stays lean.** Raw reviewer output goes into per-cycle
  files immediately (step C below) and is analyzed once, at the end. Do not
  synthesize, verify, or editorialize between cycles.

## Focus lenses

Cycle *i* uses lens *i* (the cycle cap of 5 means each lens runs at most once):

1. **Correctness & logic** — wrong behavior, broken invariants, off-by-one,
   state machine edges, concurrency/ordering.
2. **Security & tenancy** — authz, tenant isolation, injection, secrets,
   trust of client-supplied identity.
3. **Error handling & edge cases** — failure paths, partial-failure recovery,
   null/empty/oversized inputs, timeouts, idempotency.
4. **Tests & contracts** — coverage of the changed behavior, API/wire contract
   shifts, migration safety, backward compatibility.
5. **Free-roam adversarial** — no lens; find whatever the others missed.

The lens is **appended to the reviewer prompts**, phrased as
"This cycle, weight your attention toward: <lens>. Report anything you find
regardless of category." It steers attention; it must not forbid off-lens
findings. The lens does NOT go into `.cross-review-context.md` — the bundle
stays identical across cycles so cycles differ in attention, not information.

## Setup — once, not per cycle

Run the base command's steps 1–3 exactly once, in whichever mode was selected:
freeze the target, build the snapshot `<snap>`, read the PR discussion where there is
one, and write `<snap>/.cross-review-context.md` (with the user's extra focus text in
its section 5, as usual). Unless `--no-codex` was passed, also resolve the Codex plugin path once (base step 4a's
`ls -d ... | sort -V | tail -1`) and reuse the literal path in every cycle. Record
`<snap>`, `<head>`, `<base>`, and — PR mode — `<pr>`; branch mode — `<branch>`,
`<commit>`, and whether uncommitted work was folded in. Then fix `<dir>` and
`<run-id>` (short SHA `<head>`) and `mkdir -p "<dir>/<run-id>"` — the per-cycle
files are written before the combined report, so the run id must exist first.
A refused `mkdir` switches the root per the path rule's "When the write is
refused"; the run goes on.

The snapshot and its context bundle stay for the whole run and are removed only in
the Combine step, after verification. Because every cycle reviews the same frozen
snapshot, the user may keep editing the caller's checkout during the run. Every stop
after Setup runs the base command's cleanup first.

**Model selection carries across cycles.** The base command's Model selection
applies, with one rule added: a switch made in cycle *i* holds for cycle *i+1*
onward — once a pass has fallen back from `fable` to `opus`, later cycles dispatch on
`opus` directly and do not retry Fable. Never ask about the model mid-run.
With `--no-codex` every cycle, and once Codex has failed on quota every remaining cycle, runs step A with both Claude
subagents in parallel and skips step B — Codex is not retried. Each per-cycle file
header records which reviewer models ran.

## Cycle loop — for i in 1..N, strictly sequential

Codex's companion runtime holds a single result slot, so cycles cannot
overlap. Within a cycle the two reviewers do overlap:

**A.** Dispatch the independent Claude subagent (base step 4b prompt, plus the
lens sentence) in the background.

**B.** Run Codex in the **foreground** (base step 4a invocation with the lens
sentence appended to its prompt argument). Foreground is deliberate: it
serializes the cycles and its completion naturally paces the loop. Set the
Bash timeout to its maximum (600000 ms) — a review routinely outlives the
default timeout, and a killed run wastes the whole cycle.

**C.** When both are done, immediately write each raw result to its own file —
verbatim, no analysis, no commentary in the session beyond one status line
("cycle 2/3 done, N findings raw"):

- `<dir>/<run-id>/cycle-<i>-codex.md`
- `<dir>/<run-id>/cycle-<i>-claude.md`

Under the Claude-only fallback (Codex quota or `--no-codex`) the second Claude pass writes
`<dir>/<run-id>/cycle-<i>-claude-<model>.md` instead of the
`-codex.md` file, so Combine never attributes a Claude result to Codex.

Each file starts with a header line recording the cycle number and lens.
Then start the next cycle. Do not read the files back until all cycles finish.

If a cycle fails outright (subagent death, a Codex error that is not a quota
failure), record the failure in that cycle's file, tell the
user in one line, and continue with the remaining cycles — a lost cycle degrades
the vote counts, it does not abort the run. A cycle completed under the Claude-only
fallback is a full cycle: two reviewers, two votes.

## Combine — after the last cycle

Read every per-cycle file and merge:

1. **Dedup by locus.** Two findings are the same finding if they point at the
   same `file:line` region (±ε) and describe the same failure mode — judge by
   substance, not wording.
2. **Vote-count each merged finding.** A "vote" is one reviewer in one cycle
   raising it — the denominator is 2× the number of cycles that actually
   completed (a failed cycle's reviewers cannot vote, so they do not count
   against a finding). Record votes as e.g. `4/6` and list which
   cycles/reviewers raised it. High votes ≈ real; a single vote from one
   adversarial Codex pass is the noisiest possible signal.
3. **Verify the contested middle.** Findings with unanimous or near-unanimous
   votes need only a sanity check; single-vote findings and reviewer
   disagreements get the base command's evidence bar — trace the code, cite
   the guard or test that dismisses it, or mark it "unverified, leaning
   agree/disagree". Do not silently drop even 1-vote findings; they survive
   into the draft with their vote count as the caveat.
4. **Severity:** take the highest severity any reviewer assigned, then note in
   the verdict if you overrode it downward with evidence.

Verification reads code from `<snap>`. Once it is done, run the base command's step 6
cleanup, which removes the snapshot and the context bundle with it.

## Report

Base command's step 6 digest shape, with two changes:

- The findings table gains a **Votes** column (`4/6`) and is sorted by votes
  descending, then severity.
- The context line states the cycle count and lens list, so the reader knows
  what 6 votes means — and, if Codex dropped out mid-run, which cycles ran
  Claude-only. In that case the vote list names reviewer and model per vote
  (e.g. `codex ×2, claude-opus ×1`) instead of relying on the two column headers.

Same digest discipline: no per-cycle recaps, no verbatim output.

## Draft — one combined PR comment

Base command's step 7, with these deltas:

- File: `<dir>/<run-id>.md` — the `<run-id>` fixed in Setup, beside its per-cycle
  folder; no new stamp, no collision check. Then the `latest.md` links per the
  path rule.
- Header comment additionally records `cycles=<N>`:
  `<!-- cross-review: pr=<pr> head=<sha> base=<base> cycles=<N> -->`, or in branch
  mode the base command's branch header with `cycles=<N>` appended.
- The intro sentence says N independent dual-reviewer cycles were run with
  rotating focus lenses; the table carries the Votes column.
- Per-finding sections note which cycles raised it only when that is
  informative (e.g. "found only by the security lens cycle").
- Everything else — file:line citations, disagreement handling, honest
  attribution, no padding, and the closing-line rules — is inherited
  unchanged. Posting is decided next, in Post-or-hold.

The per-cycle raw files stay in `<dir>/<run-id>/` for audit; mention that folder's
absolute path once in the digest's snapshot line.

## Post or hold

**Branch mode always holds**, exactly as in the base command — even with an open
PR, and with no suggestion to commit, push, or open one. Close with the "Draft saved" line.

Base command's step 8, with its "both reviewers raised it" test replaced by
the vote signal this command exists to produce. **Auto-post** the combined
draft iff all of these hold:

- `--no-post` was NOT in the arguments;
- at least one merged finding carries **blocker or major** severity after the
  Combine step;
- that finding has **≥ 2 votes**, or was **verified against the code** in
  Combine step 3 with `file:line` evidence. A 1-vote unverified major does not
  qualify, whichever reviewer or lens produced it.

Otherwise **hold**. The closing-line formats (posted vs. held) are the base
command's step 8, using the combined draft path.

## Posting a held draft later

Identical to the base command's staleness-checked flow for held drafts, using
the combined draft file — when none is named,
`<subject>/cross-review-n/latest.md`, `<subject>` as in the base command.
