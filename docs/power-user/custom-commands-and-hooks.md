# Custom commands and hooks

Custom slash commands package your personal workflows into a single keystroke. Hooks make Claude Code react to events automatically.

---

## Custom slash commands

A custom slash command is a shortcut you define. Typing `/daily-standup` can trigger a multi-step sequence — check git log, summarize yesterday's changes, draft a standup message — all from one command. You define it once; Claude runs it on demand.

### How they work

Commands are stored as skill files. When you type `/command-name`, Claude Code loads the corresponding skill and executes its instructions. Skills can be simple (a single prompt) or complex (multi-step workflows that call other skills, search the web, or chain outputs together).

### Simple example: `/daily-standup`

This command checks recent commits and drafts a standup message:

```
/daily-standup
```

The underlying skill might look like:

```
Check git log for commits in the last 24 hours.
Summarize what changed in plain language (not commit hashes).
Draft a 3-bullet standup message: what I did yesterday, what I'm doing today, any blockers.
Keep it under 150 words.
```

### Complex example: `/research-topic`

Higher-order commands can call sub-skills and chain outputs:

```
/research-topic quantum error correction
```

The underlying skill:

```
1. Search the web for recent developments on the given topic.
2. Fetch the top 3 results and extract key findings.
3. Check if any relevant documentation exists in the current project.
4. Synthesize everything into a structured summary: overview, key points, open questions.
5. Save the summary to docs/research/[topic-slug].md
```

Commands like this replace a 10-minute manual workflow with a single invocation.

### How to create custom commands

The easiest approach is to use the skill-creator skill — a built-in meta-skill that writes other skills for you. Describe what you want in plain language:

```
Create a skill that:
1. Checks git status and lists modified files
2. Runs the test suite on only the changed files
3. Reports pass/fail with a one-line summary per file
Save it as /test-changed
```

Claude Code will write the skill file, place it in the right directory, and confirm the command is ready.

You can also write skill files manually if you want precise control over the instructions.

### Where skills are stored

| Scope | Location | When to use |
|---|---|---|
| User-level (all projects) | `~/.claude/skills/` | Commands you use across every project |
| Project-level (this project only) | `.claude/skills/` | Commands specific to this codebase |

Project-level skills take precedence over user-level skills if names conflict.

### Best candidates for custom commands

If you do something more than twice a week, it belongs in a custom command. Good candidates:

- Running your standard pre-commit checklist
- Generating a release summary from git history
- Fetching and summarizing a specific API's changelog
- Drafting emails or docs from a template
- Kicking off a multi-step deployment sequence

Start with the workflows that annoy you most — the ones where you think "I keep having to type the same thing."

---

## Hooks

Hooks are shell commands that Claude Code runs automatically when specific events occur. They let Claude Code integrate with your environment without you having to think about it.

### How hooks work

You configure hooks in `settings.json`. Each hook specifies an event to listen for and a shell command to run when that event fires. The command can be anything your shell can execute: play a sound, send an HTTP request, run a linter, write to a log file.

### Hook events

| Event | When it fires | Common use |
|---|---|---|
| `PreToolUse` | Before Claude uses any tool (file edit, bash, web search) | Validate before changes, log intent |
| `PostToolUse` | After Claude uses a tool | Auto-format after file edit, lint after write |
| `Stop` | When Claude finishes its response and hands control back | Play a completion sound, send a notification |
| `Notification` | When Claude sends a notification (background tasks) | Route alerts to Slack, email, desktop toast |

### Creating a completion sound (the most underrated hook)

Add this to your `settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "afplay /System/Library/Sounds/Glass.aiff"
      }
    ]
  }
}
```

On Windows, use PowerShell to play a sound:

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "powershell -c (New-Object Media.SoundPlayer 'C:\\Windows\\Media\\notify.wav').PlaySync()"
      }
    ]
  }
}
```

On Linux with `paplay`:

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "paplay /usr/share/sounds/freedesktop/stereo/complete.oga"
      }
    ]
  }
}
```

### Why the completion sound is underrated

When you have two or three Claude Code sessions running long tasks, you stop watching them. You switch to something else — check your phone, browse, whatever. Without a sound, you either interrupt Claude early (to check on it) or you forget about it entirely and it sits idle for ten minutes.

An audible cue eliminates both problems. You hear the chime, you switch back to the terminal. It sounds trivial. It is not trivial.

### Other hook examples

**Auto-format after any file edit:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": { "tool": "Write" },
        "command": "prettier --write {{file_path}}"
      }
    ]
  }
}
```

**Log completed tasks to a file:**

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "echo \"$(date): Claude finished a task\" >> ~/claude-activity.log"
      }
    ]
  }
}
```

**Send a Slack notification on completion:**

```json
{
  "hooks": {
    "Stop": [
      {
        "command": "curl -s -X POST -H 'Content-type: application/json' --data '{\"text\":\"Claude finished a task\"}' YOUR_SLACK_WEBHOOK_URL"
      }
    ]
  }
}
```

### How to configure hooks

Two options:

**Option 1 — Tell Claude:** Describe what you want and Claude writes the configuration for you.

```
Create a hook that plays a notification sound when Claude finishes a task.
```

Claude will write the correct `settings.json` entry for your operating system.

**Option 2 — Edit `settings.json` directly:** Open your settings file and add the `hooks` block manually using the examples above.

> **Note:** After editing `settings.json`, restart Claude Code for the changes to take effect.

> **Tip:** Start with the Stop hook and a sound. It is the single highest-quality-of-life improvement for anyone running long or parallel sessions.

---

## Related

- [Agents and teams](./agents-and-teams.md) — for parallel work across multiple Claude instances
- [Parallel sessions](./parallel-sessions.md) — for managing multiple terminals at once
- [Scheduled tasks](./scheduled-tasks.md) — for automation that runs without you present
