# Remote control and staying current

Claude Code sessions aren't tied to your desk — and the bleeding edge of AI tooling is one GitHub search away.

---

## Remote control

### What it is

Remote control lets you interact with your active Claude Code terminal session from your phone or any browser. Your terminal session streams to the Claude mobile app (iOS or Android) or to claude.ai in a browser — you can send prompts, read output, and monitor progress exactly as if you were sitting at your desk.

This is not a new session. It is access to the same session already running on your computer. Any work Claude does remotely happens in the same context, in the same files, as if you had typed the prompt locally.

### How to access

1. Start a Claude Code session in your terminal as normal
2. Open the Claude mobile app (iOS or Android) on your phone
3. Sign in with the same Claude account you use in the terminal
4. Your active session appears in the app — tap to connect

You can also access via any browser at claude.ai — look for the active session indicator in the sidebar.

### What you can do remotely

- Send prompts and receive responses
- Read all terminal output
- Monitor progress on long-running tasks
- Approve or reject actions if you are in a mode that requires approval
- Check which files Claude has modified

You cannot start a brand-new session from the mobile app. Remote control requires an already-running session on your computer.

### Reconnection after sleep

If your computer sleeps and then wakes up, the session reconnects automatically on your phone. You do not need to take any action. The session picks up where it left off as soon as network connectivity resumes.

### Practical workflow

Kick off a long task before stepping away:

```
Refactor the authentication module to use JWT refresh tokens. 
Follow the patterns in src/auth/. Run tests after each file change. 
Stop if tests fail and wait for my input.
```

Step away from your desk. Check your phone occasionally. When Claude finishes or needs input, you can respond from your phone without returning to the computer.

### Other remote access options

**Dispatch** (Desktop app feature): Allows you to start sessions or send tasks to Claude Code from your phone, without having an already-running session. Look for Dispatch in the Claude Code desktop app settings.

**Channels**: Webhook and messaging integrations that allow external systems or messaging apps to trigger Claude Code actions. Useful if you want to start Claude tasks from Slack, Telegram, or other tools.

> **Note:** Remote control requires an active local session. If your computer is powered off or Claude Code is not running, there is nothing to connect to. Use cloud scheduled tasks for work that needs to happen while the computer is off.

Official docs: https://code.claude.com/docs/en/remote-control

---

## Staying current: GitHub Trending and discovery

### The problem

New Claude Code tools, frameworks, extensions, and workflows appear on GitHub every day. There is no central registry. If you wait for a tutorial, you are already behind.

### GitHub Trending

The GitHub Trending page shows repositories gaining the most stars in a given time period. Filtering by topic reveals the current leading edge of Claude Code and AI tooling.

**Direct URL:** https://github.com/trending

**Filter options:**
- Language: filter by Python, JavaScript, etc. to match your stack
- Topic: search `AI`, `Claude`, `LLM`, `claude-code`, `mcp`
- Time range: "today," "this week," "this month" — use "this week" for a useful signal-to-noise ratio

### What to look for

- New Claude Code integrations and plugins
- MCP (Model Context Protocol) servers that add new capabilities
- Frameworks and orchestration layers
- Prompt libraries and skill collections
- Benchmarks and evaluation tools

### Automate the discovery

Claude Code can fetch GitHub Trending for you every morning. Set up a scheduled task with this prompt:

```
Fetch https://github.com/trending?since=daily&spoken_language_code=en
Filter for repositories tagged with AI, LLM, Claude, or claude-code.
Pick the 5 most relevant to my workflow (I use Claude Code for software development with JavaScript and Python).
For each repo: name, one-sentence description, star count, what it adds.
Email me the summary or save it to ~/morning-discovery.md.

Schedule: Every day at 7:30 AM
```

This delivers a curated feed of new tools without manual searching.

### Evaluating a new repo

When something on the trending list looks interesting, use Claude Code to evaluate it:

```
Clone https://github.com/example/interesting-repo and tell me:
1. What does this do in plain language?
2. Would it improve my current Claude Code workflow?
3. What would I have to install or change to use it?
4. Any red flags (security, maintenance, complexity)?
```

Claude will clone the repository, read the code and documentation, and give you an honest evaluation. You spend two minutes reading a summary instead of thirty minutes reading a README and trying to figure out if it is worth your time.

### Other discovery channels

| Source | What you find | URL |
|---|---|---|
| Anthropic changelog | Official Claude Code updates and new features | https://code.claude.com/docs/en/changelog |
| GitHub search (claude-code topic) | All repos tagged claude-code | https://github.com/topics/claude-code |
| GitHub search (MCP topic) | MCP servers that extend Claude Code | https://github.com/topics/model-context-protocol |
| X/Twitter `@ClaudeCodeLog` | Community-shared tips and new tools | https://x.com/ClaudeCodeLog |

### Filtering signal from noise

Not everything that trends is useful. Apply quick filters:

- **Stars alone mean nothing.** A repo with 3,000 stars from yesterday might be a demo, not a tool.
- **Read the README in under 2 minutes.** If you can't understand the value proposition in that time, pass.
- **Check last commit date.** A repo unmaintained for 6+ months in this space is often already obsolete.
- **Let Claude Code evaluate it.** The clone-and-evaluate prompt above takes 3 minutes and replaces 30 minutes of manual reading.

---

## Related

- [Scheduled tasks](./scheduled-tasks.md) — automate daily discovery and monitoring tasks
- [Custom commands and hooks](./custom-commands-and-hooks.md) — build a `/morning-brief` command that fetches trending repos automatically
- [Frameworks](./frameworks.md) — context for evaluating new frameworks and orchestration layers you find through discovery
