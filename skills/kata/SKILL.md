---
name: kata
description: Branch layout and delegation recipe for kata issues in omp on top of kata-plugin - the local-only integration/task branch layout, how to brief a subagent so it is assigned an issue, and the recursive merge. Use when delegating kata issues to subagents or collapsing their branches.
---

# Delegated kata work in omp

kata-plugin (`@dangerboi/kata-omp`) supplies the kata contract, each agent's kata identity, the inbox, attention,
issue assignment for subagents, and the refusal of kata refs in repository content. Do not restate or work
around any of that. This guide covers only the branch layout and how to brief subagents. `/kata-run`
(`commands/kata-run.md`) has the full procedure for a whole ready queue.

## Branches for delegated work

- **Integration branch** `kata/<run>`: created from the current branch at the start (clean working tree only;
  ask the user about uncommitted changes). `<run>` is a short kebab-case name for the theme of the work, for
  example `billing-retry-hardening`. All finished work ends up here. Your main checkout stays on it and is used
  only for merges and post-merge fixes.
- **Task branches** `kata-task/<run>/<task-slug>`: one per issue and per subagent, created from the current tip
  of `kata/<run>`, each in its own worktree at `<repo-root>/.kata-worktrees/<run>/<task-slug>` (add
  `/.kata-worktrees/` to the repository's info/exclude, `git rev-parse --git-path info/exclude`). The issue is
  done, verified, and committed there and nowhere else. Issues you work yourself get a task branch too.
- **Local only**: create with `--no-track`; never push, set an upstream, or open a PR. Never put a kata ref in a
  branch name. Merge with `--no-ff`; never rebase, squash, or amend: issue evidence SHAs must stay reachable.
- **Recursive collapse**: when a batch of task branches is finished (issues closed), group the branches that
  are likely to interact (same files, same parent issue, same subsystem; 2 to 4 per group), merge each group
  into a `kata-merge/<run>/<group-slug>` branch made from `kata/<run>` and test it, then group and merge the
  results again until one branch is left. Merge that one into `kata/<run>` with `--no-ff` and run the full
  tests. Resolve conflicts by keeping both sides' intent; never take one side wholesale. Remove merged worktrees
  and delete merged branches with `git branch -d`. The branch of an issue that is still open stays out of the
  collapse and is kept.
- **The end**: report the integration branch (base, first-parent log, diffstat, test result) and ask the user
  what to do with it: merge into the base, squash, push and open a PR, keep, or delete. Do nothing to it before
  they answer.

## Delegating an issue to a subagent

1. Create the issue's task branch and worktree from `kata/<run>`:
   ```
   git worktree add --no-track -b kata-task/<run>/<task-slug> \
     <repo-root>/.kata-worktrees/<run>/<task-slug> kata/<run>
   ```
2. Write the brief. The plugin assigns an issue to a subagent only when the brief names it, so:
   - name the issue by its qualified ref `<project>#<short_id>`, once, as the issue to work;
   - name no other issue (no sibling's ref, no parent's ref): a brief that names two issues is refused;
   - do not claim the issue yourself first, and do not tell the subagent to claim it.
3. Also give the subagent the task branch name and the absolute worktree path, and the full context: it does
   not see this conversation. Tell it to set `work.branch` to its task branch, to edit, build, test, and commit
   only in its worktree on its task branch, never to switch branches, merge, rebase, push, or touch another
   branch or worktree, and to `kata close` with its commit SHAs as evidence. A fresh worktree has no untracked
   files, so it installs dependencies there before testing. If a human must decide, it sets `work.attention`
   to `needs-human` and `work.attention_msg` to one concrete question, comments the context, and commits its
   partial work.
4. The `agent` field picks the model; omp rejects `model` on task items (only `seance` takes it):
   - `task` (omit `agent`, task role): the general-purpose subagent and the default.
   - `sonic` (smol role): only when the body names the exact change and it needs no design or investigation.
   - `scout` (smol role, read-only): investigation that must not edit. Its brief names no issue ref.
   - `reviewer` (slow role, read-only): review of a finished task branch diff
     (`git diff kata/<run>...<task-branch>`). Its brief names no issue ref.
   When unsure between `sonic` and `task`, use `task`.
5. Parallel siblings must coordinate file edits together over IRC (`write agent://<id>`), whether or not you
   expect their files to overlap. Give each one the omp agent ids of all the others, and describe each
   sibling's work in words, never by its issue ref. Before editing a file, a sibling tells the others what it
   will change there, and siblings in the same file agree on how their changes fit together. A sibling never
   duplicates, reverts, or works against another's change. A sibling that needs another's change reports the
   dependency to you; the dependent work starts from `kata/<run>` after that change is collapsed into it.
6. When a subagent exits, run `kata show` on its issue. Closed: review its task branch diff and collapse it.
   Open with the subagent's concrete question: leave it for the human. Open otherwise: the plugin handed it
   back to you (label `needs-review`, a comment, a notify). Inspect the task branch, then close it with your
   own evidence, or run `kata meta set <ref> work.attention ok` as a bash call of its own and delegate it
   again on the same branch and worktree.

## Subagents that work no issue

Merge, review, and investigation subagents get no issue. Their briefs must contain no issue ref: one ref
assigns that issue to them. Describe the changes in words and paste issue text where it is needed. They report
in their reply and run no kata command that changes an issue.
