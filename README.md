# Star Command - public demo (fake data only)

This is a **safe, public demo** of "Star Command," a local-first, human-in-the-loop command center for
running several AI coding agents at once without them stepping on each other. Everything here is
**fictional sample data** - no real projects, clients, or secrets. It exists to show how the system
is organized, not to expose any real work.

## The idea in one sentence

Run AI coding agents in isolated lanes - each with its own memory, a shared task-priority brain,
and a mandatory review gate - so one person ships software like a small, careful team.

## How it works

```
Human goal
  -> Priority Ranker (what to work on)
    -> Vault context (shared memory: priorities, project state, rules)
      -> Agent lane (one lane = one task; ownership lock)
        -> Worktree branch (isolated checkout; its own memory)
          -> PR (review-gate checklist + secret scan; never auto-merges)
            -> Human review -> Merge / update memory
```

## Why it is safer than ad-hoc AI sessions

- Isolation: one git worktree per lane -> separate working dir -> separate memory; no collisions.
- Ownership locks: one writer per repo/lane; parked lanes do not start without an override.
- Review gate: tooling never auto-merges; a human approves every merge; the reviewer never merges.
- Shared, current context lives in the vault, not in any one chat window.
- Secret + forbidden-file scanning before PRs.

## What's in this demo

- `TODO.md` - a sample ranked task queue.
- `SESSION_MAP.example.yaml` - sample lanes (fictional projects).
- `Projects/demo-web-app.md` - a sample project note.
- `Handoffs/` - a sample mid-task handoff.
- `prompts/implementer-goal.md` - a sample copy-paste agent prompt.
- `docs/example-pr-review.md` - a sample PR + review-gate checklist.

All names ("demo-web-app", "Acme", etc.) are invented. This demo carries the structure and
workflow only.
