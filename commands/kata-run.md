---
description: Work a kata project's ready queue until empty
argument-hint: <project> [label]
---
Work through kata project `$1` until its ready queue has nothing workable left. Optional label filter: `$2` (empty = no filter; add `--label $2` to every `kata ready` below when given).

Your work queue is every ready issue that is unowned OR owned by your own actor. Past sessions run as the same actor, and their unfinished claims stay owned by it, so an `--unowned`-only queue skips them forever.

This run depends on kata-plugin (`@dangerboi/kata-omp`). It supplies the kata contract in your system prompt, each subagent's kata identity and issue assignment, the inbox, attention, and the refusal of kata refs in repository content. If your system prompt has no kata contract, stop and tell the user to install that plugin. This command adds the branch layout, the fan-out, the review gate and the merge, and it overrides kata-plugin wherever the two disagree (next section).

## Where this command overrides kata-plugin

kata-plugin 4.0.0 puts three texts in front of the model: the kata contract (`<kata_contract>`; Kata's built-in text, unless a `contractSource` setting replaces it) in the lead and in every subagent it tracks, its todo rules (`<kata_todo>`) in the lead when omp's todo backend is Kata, and an assignment note in each subagent it tracks. It also writes to an issue when a subagent exits. Where they disagree with this command, follow this command:

- **Only you close, and only through the review gate.** The contract says "Close verified work with a message of 40+ characters and evidence." The todo rules say a bound subagent closes its issue itself, and "That close is expected … mark it done in your list without a close of your own." The assignment note tells each worker "When verified, YOU must then run: … close …". In this run, verified means passed the review gate, and a worker's own close is not accepted: reopen the issue and review it. Every worker brief contains the sentence "leave the Kata issue open", and the assignment note makes that exception itself: "if your task text tells you not to close issues, or to leave this issue open, do not close it; the lead closes it after its own checks." No plugin code checks for that sentence; it works only as text the worker reads.
- **Keep this run's issues out of omp's `todo`.** The todo rules say "Delegate by putting the work in the plan" and "Close before done". Do neither for this run's issues: delegate by naming the issue's qualified ref in the brief (Parallel subagents). A plain todo item whose title the brief quotes, or contains as a phrase of three or more words, is a second target beside the ref, and the plugin refuses the spawn ("names more than one ticket or plan item"). A todo item that names the issue as a ticket adds no target, but the delegate then closes the whole issue, and the spawn is refused when another open item names it.
- **Every qualified ref in a brief binds.** The plugin binds a subagent to any `<project>#<short_id>` of a registered project anywhere in its brief, and refuses a brief that has two different ones. A bound subagent is claimed onto that issue and told to close it. So a brief for a subagent that works no issue (review, merge, investigation) contains no ref at all, also not inside pasted issue text, comments or `kata show` output (parent, blockers, related issues): replace each with words. A worker's brief names its own issue's ref and no other; repeating that one ref is fine.
- **A subagent without a ref may not touch Kata.** Its assignment note says "Do not create, claim, close, comment on or edit Kata issues". A subagent that must comment or set `work.review_sha`, including one re-spawned to fix review findings, needs its issue's ref in its brief.
- **The exit overwrites the worker's attention.** When a bound subagent exits with its issue open and the issue is still assigned to it, the plugin labels the issue `needs-review`, comments "Subagent … without closing its Kata issue. Review the work and supply evidence before closing.", sets `work.attention` to `needs-human`, and replaces `work.attention_msg` with "Subagent <name> <outcome> without closing its issue; review its report and verification." A question the worker left in `work.attention_msg` is lost. So a worker also writes its question in its final comment, on a line that starts with `Question for a human:`, and you restore it (loop step 2). Without such a line, this `needs-human` is your review queue, not a question for a human.
- **Stopping early.** The contract says "If you stop before the work is done, leave the issue open, update work.attention and work.attention_msg, and run kata label add <ref> needs-review." That is allowed. Loop step 2 checks for a question to a human before it checks for `needs-review`, so the label does not turn a question into a hand-back.
- **Mission issues.** Each subagent without a ref that returns a report (reviewer, merge, scout) leaves an issue under the session's automatic parent (label `omp-session`), closed as `audit-no-change`; the first one creates that parent if the session has none. Missions are not run work: when closed, they are never in the ready queue, and the final audit's `--reason done` leaves them out. A mission whose close Kata refused for good stays open, and loop step 2 skips it.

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

1. Run `kata whoami --agent` once and note `actor=<actor>`. Also note the run start, `date -u +%FT%TZ`, for the audit in the final report.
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
2. For each issue, run `kata show <ref> --project $1` and classify it. Check the cases in this order; the first one that matches decides:
   - **Parent with open children**: skip until its children are closed, then work it last.
   - **Labeled `omp-session`, `pi-session`, `opencode-session` or `claude-session`**: a session made it as its automatic parent. Never work it as a task. If it is still open after its children closed, list it in the final report.
   - **Metadata `omp.mission` = `true`, or a body that begins "Subagent … ran this task for omp session … with no plan item or ticket of its own"**: a mission for a subagent that worked no issue. Never work it as a task. If it is still open, list it in the final report.
   - **Owned by your actor under a teammate of another live session**: skip it.
   - **Owned by you, `needs-human` or `stuck`, and `work.attention_msg` is a question**: a deliberate hand-off to a human. Skip it.
   - **Owned by you, labeled `needs-review`, with a comment "Subagent … without closing its Kata issue"**: a subagent's hand-back. This is not a question for a human, although the plugin set `work.attention` to `needs-human`. Workers of this run never close their issues, so this is also how finished work comes back. If the worker's comment on the issue has a line that starts with `Question for a human:`, restore that question with `kata meta set <ref> work.attention_msg "<question>" --project $1 --agent` and skip the issue. Else, if `work.review_sha` is the tip of the branch that `work.branch` names, take the issue through the review gate. Otherwise read the worker's comment on the issue and work it again as below.
   - **Owned by you, `work.attention` = `needs-human`, and `work.attention_msg` is not a question**: an earlier session ended mid-work. Resume it as below.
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
5. Do the work in the worktree and commit it to the task branch. Verify it there. Then run `kata meta set <ref> work.review_sha <full SHA of the branch tip> --project $1 --agent` and take the issue through the review gate (below). A `reviewer` reviews your work like any worker's; you never close an issue on your own verification.
6. If you are blocked and a human must decide, ask a question. Set `work.attention` to `needs-human` (or `stuck`). Set `work.attention_msg` to one concrete question that a human can answer without reading the transcript. Name the options when there are any. For example: "Keep the 5 s FIFO grace or make it configurable? The tests pass with both." Add a comment with the context and what you tried. Commit any partial work to the task branch so the next session can resume it, then move on. A bare status such as "blocked" or "needs review" is not allowed.
7. Collapse finished task branches into `kata/<run>` (see below) before you start any issue that depends on them. An issue that depends on another issue's change must branch from a `kata/<run>` that already contains that change.

## Parallel subagents

Independent ready issues: fan out to parallel subagents, one issue and one task branch each. Create every subagent's task branch and worktree (loop step 3) before you spawn it.

kata-plugin assigns an issue to a subagent only when its brief names that issue. So each brief names one issue — the one to work, by its qualified ref `$1#<short_id>` — and names no other issue: no sibling's ref, not the parent's ref. A brief that names two issues is refused. Repeating that one ref in the brief's commands is fine. Do not claim the issue yourself first, and do not tell the subagent to claim it: the plugin gives it the issue, its identity, and its comment and close commands.

The brief must also include the task branch name and the absolute worktree path. Tell the subagent to:
- run `kata meta set <ref> work.branch kata-task/<run>/<task-slug> --project $1 --agent` first;
- follow the issue's body AND comments;
- edit, build, test, and commit only inside its worktree, on its own task branch;
- never switch branches, merge, rebase, push, or touch another branch or worktree (reading a sibling's diff with `git diff kata/<run>...<sibling-branch>` is allowed);
- never edit the issue's body or its Acceptance: comment instead, because the lead reviews against the brief it wrote;
- never close the issue: the brief contains the sentence "leave the Kata issue open". When the work is done and verified, comment on the issue what it changed and how it verified it, then as its last command run `kata meta set <ref> work.review_sha <full SHA of its branch tip> --project $1 --agent`;
- or, if a human must decide, hand off with a question (loop step 6, written into the brief in full, because the subagent does not see this command), and also write that question in its final comment on a line that starts with `Question for a human:`, because the plugin replaces `work.attention_msg` when the subagent exits.

When a subagent exits, its issue is still open, and the plugin hands it back to you (see "Where this command overrides kata-plugin"). After every wave, run `kata show` on each issue of the wave and classify it as in loop step 2. An issue the worker closed itself broke its brief: reopen it (`kata reopen <ref> --comment "<why>" --project $1 --agent`) and take it through the review gate. If a hand-back has neither a `Question for a human:` line nor a `work.review_sha`, but the report shows that a human must decide, set `work.attention_msg` to that question yourself.

The `agent` field picks the subagent's model; omp rejects `model` on task items (only `seance` takes it). Choose from the issue body:
- `task` (omit `agent`, task role): the general-purpose subagent and the default for issue work.
- `sonic` (smol role): only when the body names the exact change (files, symbols, values) and it needs no design or investigation.
- `reviewer` (slow role, read-only, cannot edit or run builds): review only. Every issue of the run, and every change the collapse makes, gets one (see the review gate). A review brief names no issue ref: describe the change and paste the issue text.
- `scout` (smol role, read-only): investigation only; never assign it an issue to close, and never put an issue ref in its brief.

When unsure between `sonic` and `task`, use `task`.
If a `sonic` subagent hands its issue back without `work.review_sha` because the work needed design or investigation (not because it needs human input), re-spawn it as `task` on the same task branch and worktree, with the issue's comments as context.

Parallel subagents must coordinate file edits together over IRC (`write agent://<id>`), whether or not you expect their files to overlap. Give every sibling the omp agent ids of all the others, and describe each sibling's work in words, never by its issue ref. Separate worktrees keep siblings from overwriting each other's files, but every overlap becomes a merge conflict later, so coordinate to keep their branches compatible. Before editing a file, a subagent tells its siblings what it will change there. Siblings working in the same file agree on how their changes fit together: who adds a shared helper or interface, its name and signature, and where each change goes. A subagent never duplicates, reverts, or works against a sibling's change; if a sibling's change looks wrong, it raises it with that sibling. If a subagent needs a change that a sibling is making, it tells you: that is a dependency, and the dependent work waits until the sibling's branch is in `kata/<run>`.

## Review gate

No issue closes without an independent review. Only you, the lead, close the issues of this run, and only through this gate. There are no exceptions: not for small changes, not for `sonic` work, not for issues you worked yourself, not for resumed hand-backs.

An issue is ready for review when it is open and its `work.review_sha` is the tip of the branch that `work.branch` names. Without `work.review_sha`, or with a SHA that is not the tip, it is an unfinished hand-back (loop step 2).

1. **Review the diff.** Spawn one `reviewer` per issue, and the reviewers of a wave in one `task` call. Nobody reviews their own work: not the worker, and not you for an issue you worked. The brief contains:
   - the absolute worktree path, and the instruction to read files only there. The main checkout is on `kata/<run>` and does not have the change.
   - the exact patch, `git -C <worktree> diff kata/<run>...<review_sha>`, and the SHA under review.
   - the issue's body and the comments that add requirements (planning notes, a human's answers), marked as the author's stated intent, with every kata ref removed: its own, its parent's, its blockers', and any in the text. One ref would bind the reviewer to that issue and tell it to close it; two would refuse the spawn. Leave out the worker's own report: the reviewer works from the issue and the diff, not from the worker's claims.
   - the check that the body still says what you briefed. Read the issue again before you spawn: a worker that edits its body or Acceptance to match its diff is not reviewing the agreed spec. If it changed during the work, restore the body or brief the reviewer against the copy you pasted.
   - the instruction to report these as findings, in addition to bugs: an Acceptance item the diff does not meet; an edit the body does not ask for, or one in what "Not in scope" gives to another change; a name, signature or value that differs from the body; a test deleted, skipped or loosened, or an expected value changed without the body asking for it; a test that cannot fail, or that mocks the code it claims to test; an error caught and dropped.
2. **Run the acceptance yourself.** The reviewer does not build or test: its bash is limited to read-only git commands. In the task worktree, at `review_sha`, run the issue's Acceptance command and the tests of the changed code. The worker's report of its own run does not count. If the Acceptance command also runs on `kata/<run>`, run it there too: for an issue that adds or fixes behavior, it must fail there. A check that passes before and after the change proves nothing about it; treat that as a finding.
3. **Decide.** Accept only when all of these hold: the verdict is `correct` (a missing or unparsed verdict is not a pass); there is no P0 or P1 finding, whatever the verdict or its confidence; the verdict's confidence is 0.7 or higher; step 2 passed; and the tip of the branch that `work.branch` names is still `review_sha` (`git -C <worktree> rev-parse <branch>`).
   - A P2 finding: fix it on the branch, or create a follow-up issue with `--related <ref>` and name it in the close message. A P3 finding: fix it or leave it.
   - Confidence below 0.7: review once more, with the doubt from the explanation named in the brief. Still below 0.7: ask the human (loop step 6).
   - A finding you think is wrong: refute it in the review comment with evidence (a file and line, or a command and its output). Never drop a finding silently.
4. **Fix and review again.** On a rejection, fix the findings on the same task branch yourself, or re-spawn `task` on it: first set `work.attention` to `ok` (loop step 2), then write a worker brief (Parallel subagents) that names the issue's ref, pastes the findings, and contains the sentence "leave the Kata issue open". Without the ref the subagent is untracked and may not edit Kata issues, so it could not set `work.review_sha`. The fix ends with a new `work.review_sha`. The next review gets the earlier findings and `git diff <old review_sha>..<new review_sha>`, and says for each earlier finding whether it is fixed. A rejection with no finding: treat its explanation as the finding; if the explanation names nothing either, ask the human (loop step 6). After two rejected rounds, stop and ask the human a concrete question (loop step 6).
5. **Record and close.** Comment the review on the issue: the full reviewed SHA, the verdict and its confidence, each finding with what happened to it, and the commands of step 2 with their results. Then close with the reviewed SHA in the message and as evidence: `kata close <ref> --project $1 --done -m "reviewed <review_sha>: <scope, verdict, verification>" --commit <review_sha> --test "<acceptance command>" --reviewed <path> --agent`, with one `--reviewed` per changed file. The message names the SHA because `kata show` lists no close-evidence values: `kata audit closes` reports only their types, so the final audit compares the SHA it records with the review comment.

A parent goes through the gate after all its children are closed and merged into `kata/<run>`. The SHA under review is the tip of `kata/<run>`. Run the parent's acceptance command there. Give `reviewer` the parent's body, the text of each child (no refs), and `git diff <base>...kata/<run> -- <files the children changed>`. Its question: do the children together meet the parent's goal, and is every value that one child produces handled where another child consumes it?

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

**Review what the collapse changes, before step 5 removes the branches.** A clean merge of reviewed branches adds no new code. Everything else does, and gets a `reviewer` before the next merge uses it: before the combine branch (step 3), before the merge into `kata/<run>` (step 4), and before the next batch.
- a merge with conflicts: `git show --remerge-diff <merge-commit>` shows how each conflict was resolved; the brief has the text of both issues (no refs);
- a fix commit on a merge branch, on the combine branch or on `kata/<run>`: `git show <sha>`, with the failure it fixes;
- a group whose members change the same files: `git diff kata/<run>...<merge-branch>`, with the text of each member's issue, to check how the changes interact.

A merge subagent never reviews its own resolution: spawn the reviewers after its level ends. On `incorrect`, fix on the same branch and review the fix; keep the branch until this review passes. Comment the result on every issue whose change it touches.

5. **Clean up.** For every merged task and merge branch: `git worktree remove <path>`, then `git branch -d <branch>`. Use `-d`, never `-D`: `-d` refuses to delete a branch that is not merged into `kata/<run>`, which tells you that something was not collapsed.

A merge subagent works no issue. Its brief must contain no issue ref at all: one ref would assign it that issue, and two would refuse the spawn. Give it the merge branch, the absolute worktree path, the member branches in order, and for each member what its change does, with the issue's text pasted where that is needed. It reports in its reply and runs no kata command that changes an issue.

Resolving conflicts: keep the intent of both sides. Read both issues (`kata show`) and both diffs first. Never take one side wholesale (`-X ours`, `-X theirs`, `git checkout --ours/--theirs`) unless the other side's change is fully contained in it. If you cannot tell how the two changes combine, give the conflict to a `task` subagent with both issues' text pasted (no refs) and both diffs as context, or ask the user. Never edit or rewrite the task branches themselves to avoid a conflict.

## Final report

When nothing workable is left and every finished task branch is in `kata/<run>`:
1. Audit the closes of this run. List them with `kata audit closes --project $1 --actor <actor> --reason done --since <run start> --json`, and skip the automatic session parents (loop step 2); missions close as `audit-no-change`, so `--reason done` already leaves them out. For each other close, the row's `evidence_types` must include `commit` and `test`, and its `message` must name the reviewed SHA that the review comment on that issue records; that SHA must be reachable from `kata/<run>` (`git merge-base --is-ancestor <sha> kata/<run>`). Evidence values are not readable from `kata show`, so compare the close message from the audit rows. Reopen each close that fails (`kata reopen <ref> --comment "<why>" --project $1 --agent`), take it through the review gate, and collapse again.
2. Report what you closed, with a review ledger: for each issue, the reviewed SHA, the verdict and its confidence, and each finding as fixed, deferred (with its follow-up issue) or refuted.
3. List every issue still open in the queue with its ref, its title, its task branch if it has one, and the exact question a human must answer to unblock it. For a parent, the question is the child it is waiting on. Every open issue must have an actionable question in this list.
4. Show the integration branch: its name, the base it started from, `git log --oneline --first-parent <base>..kata/<run>`, `git diff --stat <base>...kata/<run>`, and the test result on `kata/<run>`.
5. Ask the user what to do with `kata/<run>` (use the `ask` tool) and wait for the answer. Offer at least: merge it into `<base>`; squash it into one commit on `<base>` (the SHAs recorded on issues then exist only on `kata/<run>`, so keep that branch or the evidence is lost); push it and open a PR; keep it as is; delete it (`git branch -D`; the work and the recorded SHAs are lost unless merged elsewhere). Do nothing to `kata/<run>` or `<base>` until the user answers, then do exactly what they chose.

Issue refs belong in kata commands and in the one brief that assigns an issue. Never cite them in deliverables (code, tests, docs, file or directory names, branch names, commit and merge messages), and do not ask subagents to; describe the change in words, and record commit SHAs and doc paths on the issue instead.
