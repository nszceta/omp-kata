# omp-kata

Ready-queue runs for [kata](https://github.com/kenn-io/kata) in [omp](https://github.com/can1357/oh-my-pi): subagent fan-out on task branches and a recursive merge back into one integration branch.

This plugin is a layer on top of [kata-plugin](https://github.com/Dangerboi/kata-plugin) (`@dangerboi/kata-omp`), which it requires. It is prompt text only: a skill for planning kata issues and a slash command that executes them. Everything else about kata in omp comes from kata-plugin (see its [omp reference](https://github.com/Dangerboi/kata-plugin/blob/main/docs/reference/oh-my-pi.md)): the agent contract, per-agent identity, issue assignment for subagents, the inbox, attention, the `/kata` command, and the refusal of kata refs in repository content.

Earlier versions of this repository were a standalone omp extension that did those things itself. That extension is retired; its last state is on the `dev` branch. Use kata-plugin instead.

## Install

Install kata-plugin first (see its [install guide](https://github.com/Dangerboi/kata-plugin/blob/main/docs/how-to/install.md)), then:

```sh
git clone https://github.com/nszceta/omp-kata ~/src/omp-kata
omp plugin link ~/src/omp-kata
```

Requirements are kata-plugin's: omp ≥ 19.3.0 and `kata` ≥ 0.23.0. This plugin has no settings, no extension code and no dependencies. It does not use omp's `todo`.

## `/kata-run <project> [label]`

Markdown slash command (`commands/kata-run.md`). It prompts the agent to list `kata ready --project <project>` twice, once with `--unowned` and once with `--owner <own actor>` (filtered by `--label` when given). The own-actor list is needed because earlier sessions run as the same actor, and their unfinished claims stay owned by it. The agent then works each issue, verifies it and closes it with evidence. It resumes issues an earlier session or a subagent left unfinished, skips deliberate hand-offs to a human, skips the automatic parents that sessions create, and leaves parents with open children for last. It fans independent issues out to subagents and stops when nothing workable is left. A blocked issue must get a concrete human-answerable question.

The run works on a local-only integration branch `kata/<run>`, named for the theme of the run and created from the current branch (a dirty working tree is a question for the user, not something to carry along). Every issue, whether a subagent or the main agent works it, gets its own local-only task branch `kata-task/<run>/<task-slug>` from the integration branch, in its own worktree under `.kata-worktrees/<run>/` (excluded through `.git/info/exclude`), and is done, verified and committed there. Finished task branches are merged back in a fixed shape: branches likely to interact (same files, same parent, same subsystem) are grouped 2–4 at a time into `kata-merge/<run>/<group-slug>` branches that are tested, a level with two or more groups is delegated to parallel subagents, then one `kata-merge/<run>/combine` branch merges the batch together and is merged once into `kata/<run>`, which is tested in full. Nothing is pushed. At the end the agent reports the integration branch and asks what to do with it.

### How it uses kata-plugin

- **One issue per brief.** kata-plugin assigns an issue to a subagent when its brief names that issue's qualified ref, and refuses a brief that names two. The command tells the lead to name exactly one ref per issue brief, and to describe siblings in words.
- **Merge, review and investigation subagents work no issue.** Their briefs contain no ref, so the plugin runs them untracked.
- **Hand-backs.** A subagent that exits without closing its issue is handed back to the lead by the plugin (`needs-review`, a comment, a notify). The command tells the lead to check every issue after a wave and to close it, delegate it again, or leave a concrete question for a human.
- **`work.branch`.** The plugin does not record branches; the command has each worker set `work.branch` to its task branch so a later session can resume it.

## `kata` skill

`skills/kata/SKILL.md` is for planning: how to break a goal into kata issues that `/kata-run` can execute. It covers cutting work into issues that fit one task branch, writing a body a subagent can work from alone, ordering with `--blocked-by`, grouping under a parent, labeling a plan so a run can select it, and what to do when two parallel issues change the same file.

## Limits

- The branch and merge rules are instructions to the model. Nothing enforces them.
- The command cannot check that kata-plugin is loaded beyond seeing its contract in the system prompt.
