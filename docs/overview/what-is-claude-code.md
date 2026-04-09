# What is Claude Code?

Claude Code is the same AI brain as Claude.ai, but with a body — it has hands. While Claude.ai is a chat interface where you ask questions and read answers, Claude Code can open files, write and edit code, run terminal commands, commit to Git, browse the web, and control external apps like Notion or Figma. The difference is agency: Claude.ai advises, Claude Code acts.

## The mental model

Think of Claude.ai as a brilliant consultant you can call on the phone. They give you great advice, but they cannot touch your computer. Claude Code is the same consultant, but they are sitting next to you at your desk with their own keyboard. They can type, run programs, check the result, fix what went wrong, and keep going until the job is done — all without you having to manage every step.

This is what "agentic" means: Claude Code can take a sequence of actions autonomously to complete a goal, not just respond to a single question.

## What Claude Code can do

| Capability | What it means in practice |
|---|---|
| Edit files | Create, modify, rename, and delete files in your project |
| Run commands | Execute terminal commands: install packages, run tests, start servers |
| Read the codebase | Scan your entire project to understand context before acting |
| Commit code | Write a commit message and commit changes to Git on your behalf |
| Browse the web | Fetch pages, read documentation, research libraries |
| Control external apps | Via MCPs: talk to Notion, Figma, Linear, Supabase, Stripe, and more |
| Spawn sub-agents | Delegate subtasks to parallel workers that report back |
| Run on a schedule | Execute tasks at set times, even when you are not at your computer |

## How it differs from Claude.ai

Claude.ai resets every conversation. It has no persistent memory of your project, cannot see your files unless you paste them in, and cannot change anything on your machine. Every session starts from scratch.

Claude Code is anchored to your project folder. It reads your files from disk at the start of each session, follows the instructions in your `CLAUDE.md` file, remembers what it built (via Git history), and can pick up where it left off. It is a development environment, not a chat window.

> **Note:** Claude Code uses the same Claude models as Claude.ai (Sonnet, Opus, Haiku). The difference is the tooling wrapped around the model, not the model itself.

## Surfaces: where Claude Code runs

Claude Code is not tied to one application. The same tool runs in several different environments, and you can choose whichever fits your workflow.

| Surface | Best for |
|---|---|
| Terminal | Maximum power, full control, recommended for experienced users |
| VS Code (integrated terminal) | Best starting point for beginners — code editor + file explorer + terminal in one window |
| Desktop app | Visual diff review, scheduled tasks, a more GUI-friendly experience |
| Web (`claude.ai/code`) | No local install needed, works from any browser |
| JetBrains IDEs | IntelliJ, PyCharm, WebStorm users who want Claude Code inside their existing editor |

The [Choosing your surface](../getting-started/choosing-your-surface.md) guide covers each option in detail. If you are new, start with VS Code.

## What Claude Code is not

Claude Code is not a magic button that produces finished software from a vague idea. It is a highly capable collaborator that executes well when given clear goals and good context. The quality of your instructions directly affects the quality of its output. The [Mindset](../core/mindset.md) guide covers how to think about this relationship.

Claude Code is also not free to run indefinitely. Every action — every prompt, every file read, every command — consumes tokens from your context window. Understanding [context](../core/context-window.md) and [context rot](../core/context-window.md) is essential to using it well.

## Further reading

- Official overview: https://code.claude.com/docs/en/overview
- [Key concepts glossary](./key-concepts.md)
- [Installation](../getting-started/installation.md)
- [Quickstart](../getting-started/quickstart.md)
