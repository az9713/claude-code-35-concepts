# Parallel sessions

Multiple sessions let you work on different parts of a project in parallel — but only with proper isolation.

---

## Multiple sessions

### The appeal

Opening three terminals, each running a Claude Code session on a different part of the project, feels powerfully productive. One session works on the frontend, one writes tests, one updates documentation. Everything happens at once.

This is real. Parallelism does speed things up — under the right conditions.

### The reality

The practical ceiling is 2-3 sessions. Beyond that, the overhead of context-switching between terminals, reviewing multiple outputs, and coordinating what each session is doing starts eating into any time savings. Running 9 sessions simultaneously does not produce 9x output. It produces confusion.

This is sometimes called "productivity theater" — lots of visible activity, but the net output per hour is lower than a focused single session would have produced. The number of terminals is not the metric. The coherence of the work is.

### The core problem: file conflicts

The most serious issue with multiple sessions is not cognitive overhead — it is file conflicts. If two sessions are both editing `src/auth.js`, the second write overwrites the first. Neither session knows this happened. You end up with a file that represents the work of only one session, with the other session's changes silently lost.

This is not a hypothetical edge case. It happens routinely when sessions work in the same codebase without boundaries.

### When multiple sessions make sense

Multiple sessions work well when the work is cleanly separated:

- Session A: frontend components (touches nothing in `src/api/`)
- Session B: API endpoints (touches nothing in `src/components/`)
- Session C: documentation in `docs/` (touches no source files)

If you can draw hard boundaries between what each session touches, file conflicts become unlikely. The moment those boundaries blur, you are one overwrite away from lost work.

---

## Git worktrees

Git worktrees solve the multi-session conflict problem by giving each session its own isolated copy of the project files.

### The analogy

Without worktrees: three people sharing one notepad, each writing on different sections at the same time. Someone's work gets smudged or overwritten every time someone else reaches across.

With worktrees: three people sitting at separate desks, each with their own copy of the notepad. They work independently, then bring their copies together at the end to merge the changes.

Each worktree is a real directory on disk with its own branch — changes in one worktree do not affect any other.

### How to use worktrees

```bash
# Start your main session as normal
claude

# In a second terminal, start a worktree session
claude --worktree frontend-design

# In a third terminal, start another worktree session
claude --worktree auth-flow
```

Each `--worktree` flag creates a new branch and a separate working directory. The sessions can run simultaneously without any risk of overwriting each other's files.

### What happens under the hood

When you run `claude --worktree frontend-design`, git creates a linked working tree — a full checkout of the repository on a new branch called `frontend-design`, in a directory alongside your main project. It shares the same git history and object store as your main checkout, but has its own working files and index.

You get full isolation without duplicating the entire repository. Changes are tracked per-branch as normal git commits.

### When all sessions finish: merging

Return to your main session and ask Claude to merge:

```
Merge the worktrees. The frontend-design branch added new components in src/components/.
The auth-flow branch modified src/auth/ and added new routes.
Resolve any conflicts — prefer auth-flow's route structure if there is overlap.
```

Claude will merge the branches into main, flag any conflicts for you to review, and clean up the worktree directories when done.

You can also merge manually using standard git:

```bash
git merge frontend-design
git merge auth-flow
# Resolve conflicts if any, then commit
git worktree remove ../frontend-design
git worktree remove ../auth-flow
```

### Requirements

- The project must be a git repository (`git init` or cloned from remote)
- Some familiarity with git concepts (branches, merges, conflict resolution)
- Enough disk space for multiple working copies (usually not a concern for code projects)

### Who should use worktrees

Worktrees are the right tool if you have hit the file-conflict problem at least once and you understand basic git. If you have never had a session overwrite another session's work, you may not need them yet. Start with clearly separated single sessions and reach for worktrees when the pain is real.

> **Warning:** Do not delete worktree directories with `rm -rf`. Use `git worktree remove` or Claude's merge command, otherwise git tracking gets out of sync.

> **Tip:** Name worktrees after the task, not the session number. `frontend-redesign` is easier to track than `session-2` when you come back to it later.

---

## Comparison: session approaches

| Approach | Isolation | Complexity | Best for |
|---|---|---|---|
| Single session | N/A | Low | Most tasks |
| Multiple sessions (no worktrees) | None (file conflicts possible) | Low | Truly separate file trees |
| Multiple sessions + worktrees | Full (per-branch) | Medium | Parallel work on same codebase |
| Agent teams | Coordinated (agents communicate) | High | Complex parallel tasks with dependencies |

---

## Related

- [Agents and teams](./agents-and-teams.md) — let Claude manage parallelism automatically instead of doing it manually
- [Custom commands and hooks](./custom-commands-and-hooks.md) — automate coordination steps within a session

## Official docs

- Git worktrees and common workflows: https://code.claude.com/docs/en/common-workflows
