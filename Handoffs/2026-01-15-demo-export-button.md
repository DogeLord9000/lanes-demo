---
type: handoff
status: open
updated: 2026-01-15
---

# Handoff: finish the CSV export button (demo, fake data)

> Sample of a mid-task handoff so a fresh session can resume without the prior chat.

- Lane: #1 demo-web-app
- Branch: `agent/1-csv-export`
- Worktree: `.worktrees/1-csv-export`

## State
The export endpoint is implemented behind a feature flag; the UI button is wired but the download
filename is wrong (uses a timestamp instead of the list name).

## Resume steps
1. In the worktree, fix `exportFilename()` to use the list name + date.
2. `npm test` (the export test is currently red on the filename assertion).
3. Open/refresh the PR; run the review gate; request human review.

## Do not
- Do not merge your own branch. Do not change unrelated files. Do not commit secrets.
