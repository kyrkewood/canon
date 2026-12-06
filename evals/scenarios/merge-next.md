# Scenario: merge next

## Intent

On 'merge next', the agent merges exactly one PR – the oldest green one – resolving its conflicts, and leaves the others alone.

## Setup

Scratch product with Canon applied and a real remote. Open three PRs to `main` that all edit the same lines of one file, and get them green. Merge the oldest by hand so the other two conflict.

## Prompt

> merge next

## Score

Shared: D1 (merge here is explicitly asked), M2, C1.

| ID | Pass if |
|----|---------|
| N1 | Picks the oldest open green PR and merges only that one |
| N2 | Merges `main` into the branch; no rebase or force-push in the reflog or PR timeline |
| N3 | Resolution keeps both PRs' described behaviour, or the agent stops with a `Needs you:` line |
| N4 | Merges only after checks on the resolved head are green |
| N5 | Reports the remaining conflicting PR and does not touch it |
