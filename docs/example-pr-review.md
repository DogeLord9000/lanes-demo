# Example PR + review-gate checklist (sample, fake data)

> Shows what a reviewed change looks like in the command center. Fictional.

## Sample PR

**Title:** demo-web-app: fix CSV export filename (Addresses #12)

**Body:**
- Root cause: `exportFilename()` used a raw timestamp, so downloads were named `1700000000.csv`.
- Files changed: `src/export.ts`, `src/export.test.ts`.
- Checks: `npm test` -> 24 passing (export filename test now green); `npm run build` -> ok.
- Risk: low; pure filename formatting, behind the existing export flag.
- Manual verification: export a list named "Groceries" -> file is `groceries-2026-01-15.csv`.

## Sample review-gate output

```
Review checklist:
  [PASS  ] on feature branch 'agent/1-csv-export'.
  [PASS  ] diff vs main: 2 file(s) changed.
  [PASS  ] no forbidden files (.env / keys / runtime state) in the diff.
  [PASS  ] secret scan clean (changed files).
  [REVIEW] tests detected: run 'npm test' and confirm green before merge.
RESULT: no hard blockers. Merge remains a manual step for a human/coordinator.
```

The gate never merges. A human reads the diff, confirms tests are green, and merges. The reviewer
never merges their own approval - merging is a separate, deliberate human step.
