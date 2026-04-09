# Frameworks

Frameworks like GSD, BMAD, and Superpowers add orchestration on top of Claude Code — but most users don't need them.

---

## What frameworks are

A Claude Code framework is a GitHub repository that wraps Claude Code with additional structure. Frameworks change how Claude plans work, tracks progress, executes multi-step tasks, and manages context across long sessions. They do this primarily through elaborate system prompts, skill files, custom commands, and structured workflows that you install on top of a base Claude Code setup.

Frameworks are not plugins or extensions in a technical sense — they are opinionated configurations that change Claude's behavior.

---

## Popular frameworks

| Framework | What it adds | Best for |
|---|---|---|
| GSD (Get Stuff Done) | Structured task management, context rot prevention, step-by-step execution with checkpoints | Long multi-phase projects where context drift is the main problem |
| BMAD (Be My Agile Developer) | Agent-based development methodology, role-based agents (PM, architect, developer, QA), structured handoffs | Teams or solo developers who want a formalized agile process baked into Claude |
| Superpowers | Extended skill library, parallel agent orchestration, enhanced memory system | Power users who want a larger built-in command library and agent coordination |

> **Note:** Framework GitHub URLs change as projects evolve. Search GitHub directly for the current repo: `github.com/search?q=claude+code+gsd`, `bmad-method`, or `claude-superpowers`.

---

## The case for frameworks

Frameworks provide genuine value in specific situations. A large project with many moving parts — multiple developers, long development arcs, frequent context resets — benefits from the structure a framework imposes. Without external scaffolding, long projects suffer from context rot: Claude loses track of earlier decisions, repeats work, or contradicts itself. Frameworks address this by encoding project state, progress, and decisions in structured files that persist across sessions.

BMAD in particular is well-suited to teams that want a consistent development methodology rather than ad-hoc prompting. GSD's checkpoint system is useful when you need to hand off work between sessions without losing thread.

---

## The case against frameworks

Claude Code evolves quickly. Features that once required a framework — structured memory, multi-agent orchestration, skill systems, planning modes — have been absorbed into Claude Code natively. This trajectory continues. Frameworks become less differentiated over time as the base product catches up.

Adding a framework also adds complexity. You now have a layer of configuration between you and Claude. When something goes wrong, you debug the framework before you debug the task. Documentation lags behind the framework's actual behavior. You spend time understanding the framework's conventions instead of shipping work.

There is also a psychological trap worth naming: "one framework away from mastering Claude Code" thinking. The sense that the right framework will unlock your full productivity. This is the same pattern as "one productivity app away from being organized." The framework is not the missing ingredient. Fundamentals are.

Less is more. The fewer layers between your intent and Claude Code's execution, the faster things move and the easier debugging becomes.

---

## The right time to use a framework

Consider a framework when all three conditions are true:

1. You have used Claude Code consistently for at least a few months and understand what it does natively
2. You have a specific, recurring problem that Claude Code does not solve on its own (context rot across a 3-month project, team coordination with shared memory, etc.)
3. You have evaluated what the specific framework adds and confirmed it addresses your specific problem

If you cannot articulate the problem the framework solves, you do not need the framework.

---

## Recommendation for beginners

Do not start with a framework. Master the fundamentals first.

Learn CLAUDE.md, custom commands, hooks, plan mode, and context management before reaching for external orchestration. Most of what frameworks provide, you can approximate with good CLAUDE.md hygiene and a handful of custom commands. Once you understand the limits of that approach from direct experience, you will know whether a framework is the answer.

If you do evaluate a framework, clone it and read its skill files before installing anything. The skill files reveal what the framework actually does. Many of them will look familiar — you may already be doing the equivalent manually.

---

## Related

- [Custom commands and hooks](./custom-commands-and-hooks.md) — build your own lightweight framework with skills and hooks
- [Agents and teams](./agents-and-teams.md) — native parallel agent orchestration without a framework
- [Parallel sessions](./parallel-sessions.md) — native multi-session workflow
