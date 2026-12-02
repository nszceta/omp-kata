# omp-kata

Ready-queue runs for [kata](https://github.com/kenn-io/kata) in [omp](https://github.com/can1357/oh-my-pi): every ready issue gets its own task branch, worktree and subagent, passes a review gate, and is merged back through a fixed collapse shape into one local integration branch.

The run is prompt text: a slash command that executes a plan, and a skill that helps you write one. Everything else about kata in omp — identity, issue assignment, the inbox, attention, the contract — comes from [kata-plugin](https://github.com/Dangerboi/kata-plugin).

## When to use it

Use `/kata-run` when the work is already cut into kata issues that can each be built and verified alone, and you want them executed in parallel with independent review instead of one at a time. Use the `kata` skill first if the issues are not written yet.

Do not use a run to decide what to do. An open design question belongs in a comment or a human answer before the run starts; an issue that begins with one ends as a hand-off.

## Requirements

- omp ≥ 19.3.0 and `kata` ≥ 0.23.0 (kata-plugin's requirements).
- [kata-plugin](https://github.com/Dangerboi/kata-plugin) installed (`@dangerboi/kata-omp`); checked against 4.0.0. omp's todo backend need not be Kata for this command, which keeps the run's issues out of `todo`.
- A clean working tree in the repository you run it in.

## Install

Install kata-plugin first, then:

```sh
git clone https://github.com/nszceta/omp-kata ~/src/omp-kata
omp plugin link ~/src/omp-kata
```

Start a new omp session. `/kata-run` is then available as a slash command, and the `kata` skill loads when a task matches it.

## Quick start

**1. Write the plan.** Each issue is one change with an acceptance the worker can run, and a body the worker can execute without your conversation:

```sh
kata create "Cap retry backoff at 30 s" \
  --project myproj --label billing-hardening \
  --idempotency-key cap-retry-backoff \
  --body "$(cat <<'EOF'
Goal: no retry waits longer than 30 s, so a stalled queue cannot sleep through an incident.
Where: src/retry.ts, `backoffDelay`; tests in src/retry.test.ts.
Change: clamp the computed delay to 30_000 ms after jitter.
Not in scope: the retry count and the queue's drain loop.
Acceptance: `npm test -- retry` passes, and its `caps backoff` case fails on the integration branch before the change.
EOF
)" --agent
```

`--blocked-by <ref>` orders an issue behind another. `--parent <ref>` groups issues whose branches the run should merge together. `--label` selects the plan.

**2. Run it.**

```sh
/kata-run myproj billing-hardening
```

`myproj` is kata's project name; the label is optional and selects one plan. Without it, the run works the whole ready queue. It stops when nothing workable is left.

**3. Answer what the run asks.** A blocked issue gets one concrete question and the run continues with the rest. At the end it shows the integration branch and asks what to do with it: merge, squash into one commit, push and open a PR, keep it, or delete it. Nothing leaves the machine until you choose.

## What a run does

1. **Lists the queue** — ready issues that are unowned or owned by your actor, because earlier sessions run as the same actor.
2. **Classifies each issue** — parents with open children wait; session parents and mission issues are skipped; a hand-off with a question to a human is skipped; a finished subagent hand-back goes to review.
3. **Creates one task branch and worktree per issue** from the tip of `kata/<run>`. The main checkout stays on `kata/<run>` and is used only for merges.
4. **Fans out** independent issues to subagents. Each brief names its issue, its branch and its worktree, and says “leave the Kata issue open”.
5. **Reviews every finished branch** through the review gate (below).
6. **Collapses** finished branches into `kata/<run>` in a fixed shape and reviews what the collapse changed.
7. **Audits and reports** every close, then asks what to do with the branch.

| Branch | Purpose |
|---|---|
| `kata/<run>` | integration branch; all work lands here, one merge commit per batch |
| `kata-task/<run>/<slug>` | one issue, one worker, one worktree |
| `kata-merge/<run>/<group>` | temporary; group members merged and tested together |
| `kata-merge/<run>/combine` | temporary; the batch combined before its single merge |

All branches are local, created with `--no-track`, and never pushed.

## The review gate

No issue closes without an independent review. Workers never close their issues: when a branch is ready, the worker comments what it changed and how it verified it, then sets `work.review_sha` to the branch tip and stops.

The lead then:

1. **Spawns a `reviewer`** with the absolute worktree, the exact patch (`git diff kata/<run>...<review_sha>`), and the issue text marked as the author's intent, with every kata ref removed. Findings include bugs, missed acceptance items, out-of-scope edits, changed interfaces, weakened or vacuous tests, and dropped errors.
2. **Runs the acceptance itself.** The reviewer only reads; the lead runs the acceptance command and the tests of the changed code at `review_sha`. If the command also runs on `kata/<run>`, it must fail there for a behavior change — a check that passes before and after proves nothing.
3. **Decides.** Accepted only when the verdict is `correct`, there is no P0 or P1 finding, confidence is at least 0.7, the acceptance passed, and the branch tip is still `review_sha`.
4. **Fixes and reviews again** if rejected. After two rejected rounds the issue goes to a human with a concrete question.
5. **Records and closes** with the full reviewed SHA in the review comment and in the close message, plus `--commit`, `--test` and `--reviewed` evidence.

The final report audits every close with `kata audit closes`: the close must carry `commit` and `test` evidence, name the reviewed SHA, and that SHA must be reachable from `kata/<run>`. A close that fails the audit is reopened and sent back through the gate.

Conflict resolutions and fix commits made while collapsing are reviewed too, and a parent issue is reviewed for whether its children fit together.

A worker that must stop early writes its question in its final comment on a line starting with `Question for a human:`. The plugin replaces `work.attention_msg` when a subagent exits with the issue still assigned to it, so the run restores the question from the comment and leaves the issue for you.

## Writing a plan

The `kata` skill holds the details. The short version:

- **One issue, one change that can be verified alone** on its own branch from the integration branch. Otherwise merge it with what it needs, or order it.
- **Body order:** Goal, Where, Change, Not in scope, Acceptance. The body is the worker's whole specification.
- **Acceptance is a command** the worker can run in its worktree. For a behavior change, name a check that fails today and passes afterwards, and list behavior that must not change.
- **`--blocked-by`** for anything that needs another issue's change in its tree.
- **`--parent`** to group issues whose branches should be merged together and reviewed as a set.
- **File overlap:** same lines → one issue; one builds on the other → `--blocked-by`; different parts → keep parallel under one parent and state who owns what.
- **`--idempotency-key`** on every create, so a retried planning step does not duplicate.

## Commands you will see

| Command | What it is for |
|---|---|
| `kata ready --project <p> --unowned --agent` | the queue the run starts from |
| `kata show <ref> --project <p>` | body, comments, metadata, relationships |
| `kata meta set <ref> work.branch <branch>` | which task branch holds the work |
| `kata meta set <ref> work.review_sha <sha>` | the branch tip a worker asks to have reviewed |
| `kata close <ref> --done … --commit <sha> --test "<cmd>"` | the lead's close, after review |
| `kata reopen <ref> --comment "<why>"` | undo a close that fails the audit |
| `kata audit closes --project <p> --reason done --since <t> --json` | the final audit's rows |

## How it relates to kata-plugin

This repository is a layer, not a replacement. kata-plugin still supplies the contract in every prompt, the assignment note in each subagent, and the exit handling. `/kata-run` overrides the rules where they disagree; the command quotes each one behind the change:

- **Who closes.** Only the lead closes, through the review gate. A worker's own close is reopened and reviewed.
- **omp's `todo`.** The run's issues stay out of it; a todo title quoted in a brief would be a second target and get the spawn refused.
- **Refs in briefs.** Any qualified ref of a registered project binds a subagent, so review, merge and investigation briefs contain none, including inside pasted issue text.
- **Untracked subagents.** A subagent with no ref may not touch Kata; one that must comment or set `work.review_sha` gets its issue's ref.
- **Missions and attention.** A subagent with no issue that reports leaves a closed `audit-no-change` mission issue, and the plugin overwrites `work.attention_msg` on exit. The run skips missions and keeps human questions in comments.

The full list, with the plugin's own words, is the “Where this command overrides kata-plugin” section of [`commands/kata-run.md`](commands/kata-run.md).

## Troubleshooting

- **The run refuses to start.** The working tree has uncommitted changes. Commit, stash or abort them first; the run does not carry them.
- **An issue was handed back without `work.review_sha`.** The worker stopped before it was done. The run resumes it on the recorded branch, or asks you the worker's question.
- **An issue is skipped with a question.** Answer it in a comment and clear the flag with `kata meta set <ref> work.attention ok --agent`; the next run works it.
- **A worker closed its own issue.** The run reopens it and puts it through the gate. That is deliberate: the brief says “leave the Kata issue open”.
- **`reviewer` reports `incorrect`.** Fix the findings on the same task branch, or let the run re-spawn the worker with the findings, then review the new tip.
- **The final audit reopens an issue.** The close did not name a reviewed SHA that matches its review comment. Finish the gate, then collapse again.
- **A session parent or mission issue appears.** They are bookkeeping for subagents that work no issue; the run skips them and never works them as tasks.

## Limits

- The branch, merge and review rules are instructions to the model. Nothing enforces them; the audit is the after-the-fact check.
- The reviewer cannot build or test; its bash is limited to read-only git. The lead runs the acceptance itself.
- The confidence floor (0.7), the two-round cap and the finding thresholds are policy choices, not plugin behaviour.
- Branches stay local. Whether they are merged, squashed, pushed or deleted is your decision at the end of the run.
- The overrides are prompt-level. kata-plugin's code still records mission issues and rewrites `work.attention_msg`; the command works around both.

## Repository layout

- [`commands/kata-run.md`](commands/kata-run.md) — the slash command: queue, branches, fan-out, review gate, collapse, audit.
- [`skills/kata/SKILL.md`](skills/kata/SKILL.md) — planning kata issues for a run.
- [`package.json`](package.json) — omp plugin manifest. No extension code, settings or dependencies.

The retired standalone extension is preserved on the `dev` branch. The layered plugin starts at 0.1.0.
