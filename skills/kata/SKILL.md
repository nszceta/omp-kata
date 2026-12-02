---
name: kata
description: How to plan work as kata issues that /kata-run can execute in omp - cutting work into one-branch issues, writing bodies a subagent can work alone, ordering with --blocked-by, grouping under a parent, and handling file overlap. Use when breaking a goal into kata issues, reviewing a plan of issues, or delegating a single kata issue to a subagent.
---

# Planning kata issues for a run

`/kata-run <project> [label]` executes a plan: it gives every ready issue its own task branch, worktree and
subagent, then merges the finished branches back in groups. This guide is about writing the plan so that run
goes well. The kata contract in your system prompt already covers search-before-create, claiming and closing;
do not restate it.

## What the run does with each issue

- One issue becomes one task branch, one worktree, and one subagent.
- The subagent sees the issue's body and comments, and a short brief. It does not see your conversation, the
  plan, or its siblings' issues.
- Issues that are ready at the same time run in parallel. Their branches are merged afterwards; every file two
  of them changed is a possible conflict.
- An issue becomes ready when nothing open blocks it. A parent does not block its children, and children do not
  block their parent: the run works a parent last, after its children are closed.

## Cut the work

- **One issue, one change that can be verified alone.** If it cannot be built and tested on its own branch from
  the integration branch, it is not one issue: merge it with what it needs, or order it (below).
- **Size for one subagent.** Split an issue that needs several unrelated designs. Do not split one change into
  issues that edit the same lines.
- **Decide before you create.** A choice only the user can make is a question for the user now, not an issue.
  An issue that starts with an open decision ends as a hand-off to a human, and everything it blocks waits.
- **Title the change, not the area.** "Cap retry backoff at 30 s", not "Retry work". The run names the task
  branch from it.

## Write the body

The body is the subagent's whole specification. Write, in this order:

1. **Goal**: what must be true afterwards, in one or two sentences, and why.
2. **Where**: files, symbols and commands you already know. Leave out what you did not check.
3. **Change**: the steps or the interface, as exact as you know them. Names, signatures and values that another
   issue depends on are fixed here, word for word the same in both bodies.
4. **Not in scope**: what a neighbouring issue does, described in words, so the subagent leaves it alone.
5. **Acceptance**: the command to run and what it must show. One the subagent can run in its worktree. Write it as
   separate items: the reviewer reports each item the diff does not meet. For a change in behavior, name a check
   that fails on the integration branch today and passes afterwards, and list the behavior that must not change.

A body that names the exact change (files, symbols, values) and needs no design can go to the cheap `sonic`
subagent. Anything else goes to `task`. Say in the body when investigation is expected.

## Order and group

- **`--blocked-by <ref>` orders.** Use it whenever an issue needs another issue's change in its tree: the run
  starts the blocked issue only after the first one is merged into the integration branch.
- **`--parent <ref>` groups, and nothing more.** Put issues of one goal under one parent. The run merges
  siblings of a parent together, so their conflicts are resolved by one agent that sees all of them.
- **The parent's body is the integration check**: the goal as a whole, and the acceptance command that proves
  the children work together. No implementation work that a child should have had.
- **Label the plan** (`--label <plan-label>` on every issue) so `/kata-run <project> <plan-label>` runs this plan
  and nothing else in the project.
- Use `--idempotency-key` on every `kata create`, so a retried planning step does not create duplicates.
- Do not set `work.branch`: the run names the branches.

## File overlap

For every pair of issues that can be ready at the same time, ask whether they change the same file. If so,
pick one:

- **Same lines or the same function**: make them one issue.
- **One builds on the other**: `--blocked-by`.
- **Different parts of the file**: keep them parallel under the same parent, and in each body state which part
  it owns and what the other one adds (in words). If both need a new shared helper or type, one body owns it,
  with its name and signature written in both.

## Check the plan

- `kata ready --project <project> --label <plan-label> --agent` lists the first wave. Every issue in it must be
  workable now, alone, from the current tree. If one is not, it is missing a `--blocked-by`.
- No issue in the plan is unreachable: each one is in the first wave or blocked only by issues in the plan.
- Read each body as if it were all you had. If you would have to ask something, the answer belongs in the body.

## Delegating one issue outside a run

Kata-plugin assigns an issue to a subagent only when its brief names the issue. Name its qualified ref
`<project>#<short_id>` in the brief, name no other issue there, and do not claim it yourself first. A brief
for a subagent that works no issue (merge, review, investigation) contains no ref at all, also not inside pasted issue
text. Keep the issue out of omp's `todo` list while it is delegated. For the branch layout, the review gate and where
these rules override kata-plugin, follow `/kata-run`: the brief says "leave the Kata issue open", and you close the
issue only after a `reviewer` passes it and you have run its acceptance yourself.
