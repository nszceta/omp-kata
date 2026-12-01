---
description: Work a kata project's ready queue until empty
argument-hint: <project> [label]
---
Work through kata project `$1` until its ready queue has nothing workable left. Optional label filter: `$2` (empty = no filter; add `--label $2` to every `kata ready` below when given).

Your work queue is every ready issue that is unowned OR owned by your own actor. Past sessions run as the same actor, and their unfinished claims stay owned by it, so an `--unowned`-only queue skips them forever.

This run depends on kata-plugin (`@dangerboi/kata-omp`). It supplies the kata contract in your system prompt, each subagent's kata identity and issue assignment, the inbox, attention, and the refusal of kata refs in repository content. If your system prompt has no kata contract, stop and tell the user to install that plugin. This command adds only the branch layout, the fan-out, and the merge.

## Branch layout

All work of this run goes to one **integration branch**. Every issue is done on its own **task branch** that starts from the integration branch. When task branches are finished, you merge them back in groups until only the integration branch is left. The user decides at the end what happens to the integration branch.

```
<base> ── kata/<run>                         integration branch (destination of all work)
            ├── kata-task/<run>/<task-slug>  one per issue, one per subagent
            ├── kata-task/<run>/<task-slug>
            └── kata-merge/<run>/<group-slug> temporary, one per merge group
```

Rules for every branch of the run:
- **Local only.** Never `git push` these branches, never set an upstream, never open a PR. Create branches with `--no-track`. The branch leaves the machine only if the user says so at the end.
- **Semantic names.** `<run>` is a short kebab-case name for the theme of this run, for example `billing-retry-hardening`. `<task-slug>` describes the issue's change, for example `cap-retry-backoff`. `<group-slug>` describes what a merge group contains. Never put a kata ref in a branch name: branch names end up in merge commit messages.
- **One branch per worker.** Each task branch has its own git worktree at `<repo-root>/.kata-worktrees/<run>/<task-slug>`, so parallel subagents never share a working tree. All edits, builds, tests, and commits for the issue happen in that worktree, on that branch.
- **The main checkout stays on `kata/<run>`.** Use it only for merges and for fixes to failures found after a merge. Issue work always happens in a task worktree.
- **Keep history.** Merge with `git merge --no-ff`. Never rebase, squash, amend, or force-update a task branch or `kata/<run>`: issues record commit SHAs as evidence, and those SHAs must stay reachable from `kata/<run>`.

## Setup

1. Run `kata whoami --agent` once and note `actor=<actor>`.
2. Note the base: `git branch --show-current` (if empty, HEAD is detached; use `git rev-parse HEAD`). Run `git status --porcelain`. If it shows changes, stop and ask the user whether to commit, stash, or abort them. Do not carry uncommitted changes into the run.
3. List the queue (step 1 of the loop) and pick `<run>` from what the queue is about. If `kata/<run>` already exists, pick another name.
4. Create the integration branch and ignore the worktree directory locally (this does not change any tracked file):
   ```
   git switch --no-track -c kata/<run>
   exclude=$(git rev-parse --git-path info/exclude) && mkdir -p "$(dirname "$exclude")" \
     && { grep -qxF '/.kata-worktrees/' "$exclude" 2>/dev/null || echo '/.kata-worktrees/' >> "$exclude"; }
   ```

## Loop

1. List the queue: `kata ready --project $1 --unowned --agent` and `kata ready --project $1 --owner <actor> --agent`. Use `ready`, not `next`: `next` returns only the top issue, so skipping it would return the same issue forever.
2. For each issue, run `kata show <ref> --project $1` and classify it:
   - **Parent with open children**: skip until its children are closed, then work it last.
   - **Labeled `omp-session`, `pi-session`, `opencode-session` or `claude-session`**: a session made it as its automatic parent. Never work it as a task. If it is still open after its children closed, list it in the final report.
   - **Owned by your actor under a teammate of another live session**: skip it.
   - **Owned by you, labeled `needs-review`, with a comment "Subagent … without closing its Kata issue"**: a subagent's hand-back. This is not a question for a human. Read the subagent's report on the issue and inspect the branch that `work.branch` names. Then close the issue with your own evidence, or work it again as below.
   - **Owned by you, `work.attention` = `needs-human`, and `work.attention_msg` is not a question**: an earlier session ended mid-work. Resume it as below.
   - **Owned by you, `needs-human` or `stuck`, and `work.attention_msg` is a question**: a deliberate hand-off to a human. Skip it.
   - **Otherwise**: work it.
   To work a hand-back or a resumed issue again: run `kata meta set <ref> work.attention ok --project $1 --agent` as a bash call of its own before you claim or delegate it. If its `work.branch` names a branch that still exists, continue on that branch (`git worktree add <path> <branch>` if it has no worktree) instead of creating a new one. That branch may start from an older base: check `git log kata/<run>..<branch>` and ask the user before merging if it contains commits that are not part of this issue.
   Stop when no issue is left to work.
3. Create the issue's task branch and worktree from the current tip of `kata/<run>`:
   ```
   git worktree add --no-track -b kata-task/<run>/<task-slug> \
     <repo-root>/.kata-worktrees/<run>/<task-slug> kata/<run>
   ```
   Do this for issues you work yourself too, not only for subagents. A new worktree has no untracked files: install dependencies or other local prerequisites in it before you build or test.
4. For an issue you work yourself: `kata claim <ref> --project $1 --agent` as a bash call of its own, then `kata meta set <ref> work.branch kata-task/<run>/<task-slug> --project $1 --agent`. Follow the issue's body AND comments.
5. Do the work in the worktree and commit it to the task branch. Verify it there. Then `kata close <ref> --project $1 --done -m "<scope and verification>" <evidence> --agent`, with the task branch's commit SHAs as `--commit` evidence.
6. If you are blocked and a human must decide, ask a question. Set `work.attention` to `needs-human` (or `stuck`). Set `work.attention_msg` to one concrete question that a human can answer without reading the transcript. Name the options when there are any. For example: "Keep the 5 s FIFO grace or make it configurable? The tests pass with both." Add a comment with the context and what you tried. Commit any partial work to the task branch so the next session can resume it, then move on. A bare status such as "blocked" or "needs review" is not allowed.
7. Collapse finished task branches into `kata/<run>` (see below) before you start any issue that depends on them. An issue that depends on another issue's change must branch from a `kata/<run>` that already contains that change.

## Parallel subagents

Independent ready issues: fan out to parallel subagents, one issue and one task branch each. Create every subagent's task branch and worktree (loop step 3) before you spawn it.

kata-plugin assigns an issue to a subagent only when its brief names that issue. So each brief must contain the issue's qualified ref `$1#<short_id>` exactly once as the issue to work, and must name no other issue: no sibling's ref, not the parent's ref. A brief that names two issues is refused. Do not claim the issue yourself first, and do not tell the subagent to claim it: the plugin gives it the issue, its identity, and its comment and close commands.

The brief must also include the task branch name and the absolute worktree path. Tell the subagent to:
- run `kata meta set <ref> work.branch kata-task/<run>/<task-slug> --project $1 --agent` first;
- follow the issue's body AND comments;
- edit, build, test, and commit only inside its worktree, on its own task branch;
- never switch branches, merge, rebase, push, or touch another branch or worktree (reading a sibling's diff with `git diff kata/<run>...<sibling-branch>` is allowed);
- close the issue with its commit SHAs as evidence, or hand off with a question (loop step 6, written into the brief in full, because the subagent does not see this command).

When a subagent exits without closing its issue, the plugin hands the issue back to you: it labels it `needs-review`, comments, and notifies you. After every wave, run `kata show` on each issue of the wave. A closed issue is finished. An open issue whose `work.attention_msg` is the subagent's concrete question stays open for the human; if the message is not a concrete question but the report shows that a human must decide, write the question yourself. Any other open issue is a hand-back: handle it as in loop step 2.

The `agent` field picks the subagent's model; omp rejects `model` on task items (only `seance` takes it). Choose from the issue body:
- `task` (omit `agent`, task role): the general-purpose subagent and the default for issue work.
- `sonic` (smol role): only when the body names the exact change (files, symbols, values) and it needs no design or investigation.
- `reviewer` (slow role, read-only, cannot edit): review only. After a `task` subagent reports a non-trivial issue done, have `reviewer` check its task branch diff (`git diff kata/<run>...kata-task/<run>/<task-slug>`); on `incorrect`, fix the findings on that task branch or re-spawn `task` on it with the findings. A review brief names no issue ref: describe the change and paste the issue text.
- `scout` (smol role, read-only): investigation only; never assign it an issue to close, and never put an issue ref in its brief.

When unsure between `sonic` and `task`, use `task`.
If a `sonic` subagent ends without closing its issue because the work needed design or investigation (not because it needs human input), re-spawn it as `task` on the same task branch and worktree, with the issue's comments as context.

Parallel subagents must coordinate file edits together over IRC (`write agent://<id>`), whether or not you expect their files to overlap. Give every sibling the omp agent ids of all the others, and describe each sibling's work in words, never by its issue ref. Separate worktrees keep siblings from overwriting each other's files, but every overlap becomes a merge conflict later, so coordinate to keep their branches compatible. Before editing a file, a subagent tells its siblings what it will change there. Siblings working in the same file agree on how their changes fit together: who adds a shared helper or interface, its name and signature, and where each change goes. A subagent never duplicates, reverts, or works against a sibling's change; if a sibling's change looks wrong, it raises it with that sibling. If a subagent needs a change that a sibling is making, it tells you: that is a dependency, and the dependent work waits until the sibling's branch is in `kata/<run>`.

## Collapsing task branches into the integration branch

Collapse when a batch of task branches is finished: after a wave of parallel subagents ends, before work that depends on them starts, and always before the final report. A task branch is finished when its issue is closed. Leave the branch of an issue that is still open (a question for a human, or a hand-back you did not finish) out of the collapse and keep it, so a later session can resume it; list it in the final report.

Collapse in a fixed shape: one merge branch per group of two or more, then one combine branch, then exactly one merge into `kata/<run>`. Do not invent levels or wrap a single branch.

1. **Group** the branches to merge. Put branches together that are likely to interact, so each conflict is resolved once, by someone who sees both sides: branches that change the same files (`git diff --name-only kata/<run>...<branch>`), siblings under the same parent issue, and branches in the same subsystem. Use groups of 2 to 4 branches. Branches with disjoint files can go in larger groups, because they merge cleanly. A branch with no natural partner is a group of one: it gets no merge branch, and it waits for step 3.
2. **One merge branch per group of two or more.** Create each from the current `kata/<run>`:
   ```
   git worktree add --no-track -b kata-merge/<run>/<group-slug> \
     <repo-root>/.kata-worktrees/<run>/<group-slug> kata/<run>
   ```
   In that worktree, `git merge --no-ff -m "<what this branch adds>" <branch>` for each member, one at a time, so every conflict belongs to one known pair of changes. Run the builds and tests that cover the group. Fix any breakage with a new commit on the merge branch.
   **When there are two or more groups, delegate the whole level in one `task` call**, one subagent per group, before you merge anything yourself. A level with several groups is the fan-out this run exists for; merging them yourself in sequence is the slowest part of a run and defeats it.
3. **One combine branch for the batch.** From the current `kata/<run>`, create `kata-merge/<run>/combine` and merge into it every branch the batch produced, in group order, one at a time: the step-2 merge branches and the pass-through task branches of groups of one. Never merge one group's branch into another group's branch, and never create a second branch at this step. Run the batch's builds and tests there. If the batch produced a single branch (one group, or one task branch), skip this step.
4. **One merge into the integration branch.** In the main checkout (on `kata/<run>`): `git merge --no-ff -m "<what this batch adds>" <combine-branch>`, or the single branch from step 3, or the only task branch when the batch had one. Exactly one merge commit per batch. Run the full test suite on `kata/<run>`; fix failures with a new commit on `kata/<run>`.

The shape tells you whether the collapse went right: a task branch never has a merge commit of its own, each step-2 branch has the group's task branches as its members, and the integration branch has one merge commit per batch.
5. **Clean up.** For every merged task and merge branch: `git worktree remove <path>`, then `git branch -d <branch>`. Use `-d`, never `-D`: `-d` refuses to delete a branch that is not merged into `kata/<run>`, which tells you that something was not collapsed.

A merge subagent works no issue. Its brief must contain no issue ref at all: one ref would assign it that issue, and two would refuse the spawn. Give it the merge branch, the absolute worktree path, the member branches in order, and for each member what its change does, with the issue's text pasted where that is needed. It reports in its reply and runs no kata command that changes an issue.

Resolving conflicts: keep the intent of both sides. Read both issues (`kata show`) and both diffs first. Never take one side wholesale (`-X ours`, `-X theirs`, `git checkout --ours/--theirs`) unless the other side's change is fully contained in it. If you cannot tell how the two changes combine, give the conflict to a `task` subagent with both issues' text pasted (no refs) and both diffs as context, or ask the user. Never edit or rewrite the task branches themselves to avoid a conflict.

## Final report

When nothing workable is left and every finished task branch is in `kata/<run>`:
1. Report what you closed.
2. List every issue still open in the queue with its ref, its title, its task branch if it has one, and the exact question a human must answer to unblock it. For a parent, the question is the child it is waiting on. Every open issue must have an actionable question in this list.
3. Show the integration branch: its name, the base it started from, `git log --oneline --first-parent <base>..kata/<run>`, `git diff --stat <base>...kata/<run>`, and the test result on `kata/<run>`.
4. Ask the user what to do with `kata/<run>` (use the `ask` tool) and wait for the answer. Offer at least: merge it into `<base>`; squash it into one commit on `<base>` (the SHAs recorded on issues then exist only on `kata/<run>`, so keep that branch or the evidence is lost); push it and open a PR; keep it as is; delete it (`git branch -D`; the work and the recorded SHAs are lost unless merged elsewhere). Do nothing to `kata/<run>` or `<base>` until the user answers, then do exactly what they chose.

Issue refs belong in kata commands and in the one brief that assigns an issue. Never cite them in deliverables (code, tests, docs, file or directory names, branch names, commit and merge messages), and do not ask subagents to; describe the change in words, and record commit SHAs and doc paths on the issue instead.
