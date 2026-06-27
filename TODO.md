# Demo Task Queue (fake data)

> Sample of how the command center answers "what should I work on today?" - ranked, with one
> first action. All tasks are fictional.

## Priority system

1. P0 - time-bounded (a hard deadline). Do first.
2. P1 - important, no hard deadline.
3. Shared / collaborative, time-bounded.
4. Shared, non-urgent.
5. Cleanup / backlog / nice-to-have.

Within a tier: nearest deadline -> blockers -> what unblocks the most other work.

## Queue

- [ ] P0 Fix the demo-web-app login redirect bug (due today)
- [ ] P0 Ship the CSV export endpoint for demo-data-pipeline (due this week)
- [ ] P1 Add dark mode to demo-web-app
- [ ] P1 Write unit tests for the demo-cli-tool parser
- [ ] P2 Tidy the demo-web-app README
- [ ] P2 Remove unused config in demo-cli-tool

First action: open a lane for the login redirect bug -> `spawn-agent -Lane 1 -Task login-redirect`.
