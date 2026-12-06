# Feature: Merge next

## Purpose

With many PRs open against one branch, each merge makes some of the others conflict. Resolving them eagerly repeats the work: a PR fixed today conflicts again tomorrow. 'merge next' resolves conflicts once, on the PR about to land.

## How it should work

- Rule lives in [`docs/agent/git-delivery.md`](../agent/git-delivery.md) under *Conflicts and 'merge next'*.
- 'merge next' picks the oldest open PR to the default branch with green checks and no unresolved review; 'merge #N' names one.
- The agent merges the base in (no rebase, no force-push), resolves using both PR descriptions, waits for green checks, merges, then lists the PRs that now conflict without touching them.

## Non-goals

- No auto-merge and no bot that resolves conflicts on a schedule.
- Not a merge queue: one PR per instruction.

## Edge cases & failure modes

- Unclear intent on one side: the agent stops with a `Needs you:` line instead of guessing.
- Checks fail after the merge: fix or stop; never merge red.
- Stacked PRs: only PRs into the default branch are picked; a stack's lower layer goes first.

## Decisions

| Date | Decision | Why | Revisit when |
|------|----------|-----|--------------|
| 2026-12-05 | Resolve conflicts only on the PR about to merge | Eager resolution repeats work after every merge | If PRs usually wait days after resolution for other reasons |
| 2026-12-05 | Merge the base in, never rebase | No force-push; review history survives | If a repo requires linear history |
| 2026-12-05 | 'merge next' counts as 'merge …' for one PR only | Keeps merge authority explicit | If users want a batch form |

## Open questions

- Should 'merge next' skip PRs marked draft or labelled do-not-merge? (Drafts are already not mergeable.)
