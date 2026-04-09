# Context window

The context window is your budget for a Claude Code session — 1 million tokens that refills when you clear. Everything that happens in a session draws from this budget: your prompts, Claude's responses, every file Claude reads, every tool call it makes, and every result that comes back. When the budget runs low, the session degrades.

## What a token is

The practical mental model: **1 word ≈ 1 token**. A sentence of ten words costs roughly ten tokens. A 200-line source file might cost 500–800 tokens. A full stack trace costs less than you think; a large JSON blob costs more.

What consumes tokens in a typical session:

| Source | Approximate cost |
|---|---|
| System prompt (loaded at startup) | ~4,200 tokens |
| CLAUDE.md (your project instructions) | Varies — aim to keep it under ~800 tokens |
| Auto memory and environment info | Small, ~100–300 tokens |
| MCP tool names and descriptions | Depends on how many tools are loaded |
| Each prompt you send | Scales with length |
| Each response Claude gives | Scales with length and complexity |
| Each file Claude reads | Scales with file size |
| Each tool call and its result | Small overhead per call |

Everything above compounds. A session where Claude reads ten files, runs several shell commands, and has a long back-and-forth conversation can consume 100K+ tokens before you realize it.

## Checking your usage

Run `/context` at any point to see your current token usage and remaining budget. The output shows total tokens used, tokens remaining, and a percentage indicator.

```
/context
```

A better option is to set up a persistent status line so you always see the percentage without running a command. See [Session management](./session-management.md) for how `/statusline` works.

## Context rot

Context rot is what happens when a session runs too long. The mechanism is straightforward: every prompt you send re-transmits the entire conversation history to Claude. As that history grows, two things happen simultaneously — each new prompt costs more tokens, and Claude's effective attention on your current task shrinks relative to the total volume of context it is processing.

The practical threshold is around **200K tokens (20% of the 1M budget)**. Past that point, you will notice:

- Responses that seem to forget earlier decisions in the session
- Claude re-reading files it already read earlier
- Slower, less focused answers
- Higher token cost per prompt

The rule of thumb: if you are at 20%+ and do not have a strong reason to stay in the current session, reset. The conversation history is not your work product — your files are. The conversation is disposable.

## /clear: reset without losing work

`/clear` resets the context window to zero. This sounds alarming but is safe in practice. Your files are still on disk. Claude can re-read them in the new session. The only thing `/clear` erases is the conversation history — and in most cases, you do not need that to continue working.

```
/clear
```

**Before you clear**, if there is information from the session you want to carry forward, ask Claude for a summary:

```
Summarize what we built this session: what files changed, what decisions we made,
and what is left to do. Be concise — I'll paste this into the next session.
```

Copy the summary, run `/clear`, and paste it as the first message in the new session. You now have a fresh context window and the relevant context from the previous session, at a fraction of the token cost.

## /compact: compress instead of clear

`/compact` is an alternative to full clearing. Instead of erasing the conversation, it compresses the older parts of the conversation into a summary while keeping the recent exchanges intact. This is useful when:

- You want to continue the current task without a full context break
- The early part of the session is no longer relevant but recent work is
- You are approaching the limit but expect a few more back-and-forth exchanges

```
/compact
```

Use `/clear` for a clean break between distinct tasks. Use `/compact` when you are mid-task and want to reclaim budget without losing momentum.

## Practical workflow

**Stay under 200K tokens.** Watch the percentage. When you hit 20%, ask yourself whether the current session is the right one to finish the task in, or whether a clean start would serve you better.

**Clear aggressively.** Each new task is a good reason to clear. You lose nothing except conversation history, which your files make redundant anyway.

**Do not hoard context.** The instinct to avoid clearing because "Claude already knows all this" is usually mistaken. Re-reading a relevant file takes a few seconds and costs far fewer tokens than carrying a bloated conversation forward. Fresh context is better than stale context.

**Combine strategies.** For long sessions: use `/compact` to manage context mid-task, and `/clear` between tasks. Use `/statusline` to keep the percentage visible so you never discover you are at 80% by accident.

---

Related: [Session management](./session-management.md) | [CLAUDE.md](./claude-md.md) | [Permissions and plan mode](./permissions.md)
