# Key concepts glossary

This glossary defines every term used across the Claude Code documentation. When you encounter an unfamiliar word in any other doc, come back here first.

---

**Token** — The unit Claude Code uses to measure everything it reads and writes. One word is roughly one token. Every prompt you type, every response Claude generates, every file it reads, and every command it runs all cost tokens. Example: "Build me a landing page" costs about 7 tokens.

**Context window** — The total token budget available in a single Claude Code session. The current limit is approximately 1 million tokens. Everything that has happened in the session — your prompts, Claude's responses, files read, tool calls — lives inside this window. Run `/context` to see current usage. Example: after a long coding session, your context window might be 40% full.

**Context rot** — The gradual degradation of Claude Code's performance as the context window fills up. The more tokens already used, the less working space Claude has, and the more likely it is to lose track of earlier instructions or make inconsistent decisions. Performance starts noticeably degrading around 200K tokens used. Example: you notice Claude forgetting a constraint you set three hours ago — that is context rot.

**CLAUDE.md** — A special markdown file that lives in your project root and is automatically loaded at the start of every Claude Code session. It is the project-level instruction manual: coding conventions, tech stack, rules Claude must follow, things it must never do. Example: `CLAUDE.md` might say "Always use TypeScript. Never use inline styles. Commit messages must start with a verb."

**Skill** — A reusable prompt template that tells Claude to perform a task in a specific, consistent way. Stored as a file, callable as a slash command. Equivalent to copy-pasting a detailed instruction set every time, but packaged once and reused forever. Example: the `frontend-design` skill tells Claude exactly how to produce HTML/CSS that matches a specific visual style.

**Plugin** — The mechanism for installing skills and other extensions into Claude Code. Run `/plugin` to open the plugin/skill marketplace. Example: installing the `skill-creator` plugin gives you a specialized tool for building and testing new skills.

**MCP (Model Context Protocol)** — A standardized way to connect Claude Code to external applications and services. With an MCP installed, Claude Code can read from and write to Notion, Linear, Figma, Supabase, Stripe, and many other tools using natural language. MCPs require credentials or API keys for the service they connect to. Example: with the Notion MCP installed, you can say "summarize my project notes from Notion" and Claude Code fetches them directly.

**CLI (Command-line interface) tool** — A program that runs in the terminal. Claude Code itself is a CLI tool. Many services (Playwright, Stripe, Supabase) offer CLI tools as a faster, lighter alternative to their MCP. Claude Code can install and use CLI tools on your behalf. Example: the Playwright CLI lets Claude Code automate browser testing without the overhead of an MCP connection.

**Sub-agent** — A separate Claude Code process that Claude spawns automatically to handle a subtask in parallel. Sub-agents do their work independently and report back to the main session. You do not manage them manually — Claude decides when to use them. Example: while you are asking Claude to build a feature, it might spawn a sub-agent to search the web for the best library to use.

**Agent team** — An experimental configuration where multiple sub-agents communicate with each other (rather than just reporting back to the main session). A coordinator sub-agent manages the team. More powerful than standard sub-agents but costs more tokens and must be explicitly enabled. Example: "Create an agent team to research, design, and implement a user authentication system in parallel."

**Git commit** — A saved snapshot of your code at a point in time, stored in your project's Git history. Git commits are how you preserve working states of your code. Claude Code can create commits on your behalf. Example: after Claude builds a feature that works, say "git commit this" and Claude writes a commit message and saves the state.

**Worktree** — A Git feature that creates an independent working copy of your repository, allowing multiple Claude Code sessions to work on the same codebase in parallel without conflicting. Each session gets its own "desk" with its own copy of the files. Example: run `claude --worktree front-end-design` to start a session with its own isolated file copy.

**Permission mode** — Controls how much Claude Code can do without asking for your approval first. There are four modes: default (asks before everything), acceptEdits (auto-approves file edits), plan (read-only, no changes), and bypassPermissions (everything auto-approved). Example: experienced users typically run in bypassPermissions mode so Claude never pauses to ask.

**Plan mode** — A special mode where Claude proposes a full plan for completing your request before taking any action. Claude asks clarifying questions to fill gaps in your prompt, then presents the plan for your review. You can approve, refine, or reject before any code is written. Example: type "plan: build a login page" and Claude will ask about your tech stack, design preferences, and authentication method before touching any files.

**Slash command** — A shortcut typed directly in the Claude Code prompt, starting with `/`. Built-in examples include `/context`, `/clear`, `/model`, `/rewind`, `/loop`, and `/plugin`. You can also create custom slash commands for your own workflows. Example: `/clear` resets the session context to zero.

**Hook** — A shell command that Claude Code runs automatically before or after certain actions. Hooks let you extend Claude Code's behavior without modifying your prompts. Example: a hook that plays a sound when Claude finishes a long task, or sends you an email when a deployment completes.

**Session** — One continuous Claude Code conversation, from when you run `claude` to when you close the terminal or run `/clear`. Everything within a session shares the same context window. Example: a two-hour coding session where you build a complete feature is one session.

**Few-shot prompting** — A prompting technique where you give Claude multiple concrete examples of what you want, rather than just a description. The more specific and varied the examples, the better Claude can match the pattern. Example: instead of saying "build a navbar like the ones I like," paste in the HTML from three navbars you admire and Claude reverse-engineers the style.

**Adversarial review** — A technique for getting an honest critique of AI-generated code. Because Claude tends to be favorable toward its own output, you open a separate Claude Code session and explicitly instruct it to find flaws: "You are a skeptical senior developer. What is wrong with this code?" Example: use a fresh terminal with a different persona to catch bugs and bad patterns the first session missed.

**Status line** — A persistent bar at the bottom of your terminal that shows the current folder, model, and context window percentage. Created by running `/statusline`. Lets you monitor context usage at a glance without running `/context` every time. Example: the status line shows `my-project | Sonnet 4.6 | 12%` — you know you have plenty of context left.

---

> **Tip:** You do not need to memorize all of these before starting. Read through once to build familiarity, then refer back as you encounter the terms in other docs.
