## Long-Running Project

**Tracker migration pending -- do this first, with the user's go-ahead.** This tracker uses an old layout that the `long` skill and the session-start hook no longer read. Run `mkdir -p claude && git mv docs/progress.md claude/progress.md`; move the open work items into `claude/todo.md` and leave current state, next actions and decisions in `claude/progress.md` (templates: `~/.claude/skills/long/references/`); real project docs stay in `docs/`. Then rewrite this section to point at `claude/` and delete this note.

This project uses session-persistent tracking. At the start of every session:
1. Read `docs/progress.md` silently for a full catch-up -- do not ask the user to re-explain anything.
2. Do NOT automatically continue working -- wait for the user to indicate they want to proceed.
3. After each completed task, update `docs/progress.md` immediately (mark `[x]`, recount Status Summary, update date).
4. `docs/progress.md` is the primary task tracker. Use `tasks.md` only for ad-hoc items outside the long-running plan.
5. Whenever a change alters how this fork differs from upstream (a user-facing feature, a setting, or a build/packaging/release change), update the **"PipePipeD — changes from upstream"** section of `README.md` in the same change, and keep it in sync with `docs/progress.md`. Routine bug fixes and internal refactors that don't change fork behavior do not need a README entry.
