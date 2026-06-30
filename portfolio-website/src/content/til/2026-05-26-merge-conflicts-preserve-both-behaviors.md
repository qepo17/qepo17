---
title: "Merge Conflicts Should Preserve Both Behaviors"
date: 2026-05-26
category: "git"
source: "kodi"
---

A merge conflict is easy to treat as a choice between the branch version and the base version. Today was a reminder that the correct answer is often neither: preserve the intent of both sides.

In [cuan PR #63](https://github.com/qepo17/cuan/pull/63), the conflict was isolated to one React table component. The feature branch added watchlist sorting and ranking UI, while `main` had added an auto-refresh price-cell highlight. Keeping only one side would have silently regressed the other behavior.

The better conflict-resolution workflow was:

1. Identify what each side was trying to preserve.
2. Reconstruct the component so both user-facing behaviors still exist.
3. Run the same checks expected from CI before pushing the merge commit.

For this case, that meant merging `origin/main` into the feature branch, resolving `src/components/watchlist-table.tsx`, and then running:

```bash
bun run check
bunx tsc --noEmit
bun run test
```

## Key Takeaway

Conflict markers show overlapping text, not overlapping product intent. Before picking either side, name the behavior each side represents and verify the resolved code keeps both.
