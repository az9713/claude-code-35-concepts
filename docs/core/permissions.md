# Permissions and plan mode

Permission modes control how often Claude pauses to ask your approval. Choosing the right mode is one of the most consequential decisions you make when starting a session — it determines how fast Claude works and how much oversight you keep.

## Permission modes

Six modes are available. Each one draws a different line between automatic action and waiting for your input.

| Mode | Auto-approves | Never auto-approves | When to use |
|---|---|---|---|
| `default` | Nothing — asks before every action | Everything | First time on a new project; when you want full visibility |
| `acceptEdits` | File reads and writes | Shell commands, network requests | Daily development work after you trust the project setup |
| `plan` | Nothing — read-only analysis only | Everything (proposes but never executes) | Scoping an unfamiliar codebase; planning before committing |
| `bypassPermissions` | Everything | Protected paths (see below) | Experienced users on trusted projects who want full speed |
| `dontAsk` | Everything | Protected paths | Equivalent to bypassPermissions in most contexts |
| `auto` | Actions the AI classifier deems safe | Actions flagged as dangerous | Team/Enterprise plans only |

`auto` mode uses an AI classifier that reviews each action before allowing it. It blocks commands that look destructive even if you haven't explicitly said no. It is only available on Team and Enterprise plans.

## How to switch modes

**Shift+Tab in the CLI** cycles through `default` → `acceptEdits` → `plan` and back. This is the fastest way to change modes mid-session without retyping anything.

**Startup flag** sets the mode before the session begins:

```bash
claude --permission-mode acceptEdits
claude --permission-mode plan
claude --permission-mode bypassPermissions
```

The shorthand flag `--dangerously-skip-permissions` is equivalent to `--permission-mode bypassPermissions`. Both do the same thing — the longer flag just makes clear that you are explicitly choosing to skip all approval prompts.

**settings.json** makes a mode your persistent default so you never have to set it manually:

```json
{
  "defaultMode": "acceptEdits"
}
```

Place this file at `.claude/settings.json` inside your project, or at `~/.claude/settings.json` to apply it across all projects.

## Protected paths

Even in `bypassPermissions` mode, Claude will never auto-approve changes to certain paths. These are treated as protected regardless of your mode setting:

- `.git/` — git history and config
- `.vscode/` — editor settings
- `.idea/` — JetBrains IDE settings
- `.husky/` — git hooks
- `.gitconfig` — global git identity
- `.bashrc`, `.zshrc`, `.profile` — shell config
- `.claude/` — the Claude config directory itself (except `commands/`, `agents/`, `skills/`, and `worktrees/`)

Protection exists because changes to these files can have consequences that extend far beyond the current project — corrupting your git history, altering your shell environment, or modifying how Claude itself behaves. These are the places where an automated mistake is hardest to undo.

## Plan mode

Plan mode is a distinct way to work with Claude before any code is written. When you activate it (via Shift+Tab or `--permission-mode plan`), Claude:

1. Reads your codebase and any files relevant to the task
2. Asks clarifying questions to fill gaps in your prompt
3. Produces a detailed step-by-step plan of what it intends to do
4. Stops — it will not execute anything until you respond

No files are touched during this phase. Plan mode is read-only by design.

### Responding to a plan

After Claude presents its plan, you have three options:

- **"Yes, bypass permissions"** — approve the plan and switch to `bypassPermissions` for execution. Fastest path from plan to working code.
- **"Yes, approve manually"** — approve the plan but stay in `default` mode. Claude will pause and ask before each action during execution.
- **"Refine the plan"** — give Claude additional context, correct its assumptions, or ask for a different approach. Claude generates a revised plan before anything runs.

### Why plan mode produces better outputs

The clarifying question step matters more than it seems. A prompt like "add authentication" can mean a dozen different things. Plan mode forces Claude to surface its assumptions before acting on them. If it has misunderstood the task, you catch it before any files change — not after several minutes of misdirected edits.

Plan mode is the recommended starting point for beginners. The cost is a few extra seconds up front. The benefit is that you understand what is about to happen before it does.

## bypassPermissions: what to know

`bypassPermissions` is the mode most experienced Claude Code users settle on for daily work. It removes all approval friction, which means Claude can execute multi-step tasks without interruption.

> **Warning:** In `bypassPermissions` mode, Claude can create files, delete files, and run shell commands without pausing. Use it on projects where you understand the codebase and have git history to fall back on. If you are in an unfamiliar repository or running destructive operations, stick with `default` or `plan` mode until you know what you are working with.

The protected paths list above still applies in `bypassPermissions`. It is not truly "no limits" — it is "no prompts, except where the risk is highest."

## Practical recommendation

Start new projects in `default` or `plan` mode. This gives you visibility into what Claude does and why, which accelerates your understanding of both the codebase and Claude's decision-making. Once you are comfortable with the project and trust how Claude is operating, switch to `acceptEdits` for everyday edits, or `bypassPermissions` for longer autonomous tasks.

The goal is not to reach `bypassPermissions` as fast as possible. It is to reach it with enough context to know what you are letting run unsupervised.

---

Related: [Context window](./context-window.md) | [Session management](./session-management.md) | [CLAUDE.md](./claude-md.md)
