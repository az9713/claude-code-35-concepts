# Session management

Four tools give you control over every Claude Code session: the status line for visibility, `/rewind` for undoing mistakes, `/model` for choosing the right model, and git for permanent saves. Used together, they eliminate the frustration of lost work, expensive context, and wrong model choices.

## Status line

The status line is a persistent bar at the bottom of your terminal that displays session information at a glance. Without it, you have to run `/context` every few minutes to check your usage. With it, the information is always visible.

Set it up by running:

```
/statusline
```

After running the command, describe what you want displayed using natural language:

```
Show current folder, model name, and context window percentage.
```

Claude creates the status line based on your description. A typical result shows something like:

```
~/projects/my-app  |  claude-sonnet-4-6  |  context: 12%
```

The context percentage is the most important thing to track. When it climbs toward 20%, you know it is time to think about clearing. See [Context window](./context-window.md) for how to manage usage.

You can customize the status line at any time by describing changes in natural language — add the current branch name, remove a field you do not care about, change the layout.

## Checkpoints and /rewind

Claude Code automatically saves checkpoints as you work. A checkpoint captures the state of your session at a point in time, including what files looked like before recent changes. `/rewind` lets you return to any of those checkpoints.

```
/rewind
```

Running `/rewind` presents a list of available checkpoints. Select one, and Claude Code returns your session to that state — including reverting file changes made after that checkpoint. This is not just a conversation reset; the code itself rolls back.

Use `/rewind` when:

- You accidentally ran `/clear` while working on something and lost session state
- You do not like the direction of recent changes and want to try a different approach
- Claude went down a wrong path and you want to start from a known-good state
- You are experimenting and want an easy way to undo the experiment

**Rewind vs. git:** These operate at different levels. `/rewind` is session-level — it covers what happened in the current Claude Code session, and checkpoints are ephemeral. Git is project-level — it covers your permanent code history and persists indefinitely. Use `/rewind` for in-session course correction. Use git for durable save points you can return to later, share with others, or deploy from.

If you are doing anything risky, commit before you start. Then you have both `/rewind` for quick session-level undo and a git commit as a fallback.

## Model selection

Switch models at any point during a session with `/model`:

```
/model
```

The command presents a list of available models. Select the one you want and the switch takes effect immediately for subsequent prompts.

| Model | Capability | Token cost | When to use |
|---|---|---|---|
| Opus 4.6 | Most capable | Highest | Complex reasoning, architecture decisions, hard debugging |
| Sonnet 4.6 | Balanced | Moderate | Default for most daily work |
| Sonnet 4.6 extended | Same as Sonnet 4.6 | Moderate | Tasks that require the full 1M context window |
| Haiku | Fast, lightweight | Lowest | Simple edits, quick lookups, high-volume repetitive tasks |

**Plan impact:** The models available to you and how freely you can use them depends on your Claude subscription.

- **Pro ($20/mo):** Sonnet 4.6 is the primary model. Opus use is limited.
- **Max 5x:** Regular Opus access for complex tasks; Sonnet for daily use.
- **Max 20x:** Opus freely for most work; switch down when speed matters more than depth.

**Effort and thinking level:** Some models support an "effort" setting that controls how deeply Claude reasons before responding. Higher thinking uses more tokens but produces better results on hard problems. The default (`auto`) lets Claude decide based on the task.

```
/model opus --effort high
```

Use high effort for tasks where correctness matters more than speed: architectural decisions, tricky bugs, security-sensitive code. Use default or low effort for routine edits and lookups.

A practical pattern: use Sonnet for the bulk of a session, switch to Opus for a specific hard problem, then switch back. You get Opus-quality reasoning where you need it without paying Opus token costs throughout.

## Git commits

A git commit saves your code permanently to disk with a timestamped record of what changed and why. It is the most durable form of progress preservation in your project.

Claude Code understands natural language git instructions:

```
git commit this
```

```
commit my changes with a message describing what we built
```

When you give a natural language commit instruction, Claude:

1. Stages all relevant changed files
2. Writes a descriptive commit message based on what changed
3. Creates the commit

The result is a permanent save point that survives session resets, machine restarts, and even deleting the project folder — as long as you push to a remote.

**Why commits matter beyond saving work:**

- Required before pushing to GitHub or any remote repository
- Enable collaboration — other people can pull your changes
- Are the gateway to deployment pipelines that trigger on push
- Create a reviewable history of decisions you can reference later

**Commit before risky changes.** If you are about to ask Claude to do a significant refactor, run a destructive operation, or experiment with an approach you are not sure about, commit first. Then you have a clean revert point in git history, separate from `/rewind`.

A minimal safe workflow for a working session:

```bash
# Start of session: check where you are
git status

# During session: commit at natural checkpoints
git commit this  # or tell Claude what to commit

# End of session: push to remote
git push
```

You do not need to commit every small change. Commit when something works — a feature is done, a bug is fixed, a refactor passes tests. Think of each commit as a checkpoint you would be comfortable sharing or reverting to.

---

Related: [Context window](./context-window.md) | [Permissions and plan mode](./permissions.md) | [CLAUDE.md](./claude-md.md)
