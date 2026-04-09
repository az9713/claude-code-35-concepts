# Common issues

Each issue below includes the symptom you will observe, the most likely cause, and the exact steps to fix it.

---

## 1. Context window fills up too fast

**Symptom:** Claude seems to "forget" earlier instructions or file contents mid-session. Responses become less accurate, repetitive, or inconsistent with earlier work. Performance visibly degrades as the session continues.

**Cause:** Claude Code sessions have a finite context window. As conversation and file contents accumulate, older information gets pushed out. Long sessions, large file reads, and verbose outputs all accelerate this. This is called context rot.

**Fix:**

Check your current token usage:

```
/context
```

If you are above 150,000–200,000 tokens, clear the context:

```
/clear
```

Then summarize where you are and what the next task is in a fresh message. For long sessions, clear context proactively every few hours rather than waiting for degradation.

> **Tip:** Add a rule to `CLAUDE.md`: "Remind me to run /clear if context exceeds 150K tokens." Claude will prompt you before degradation becomes a problem.

---

## 2. CLAUDE.md instructions not followed

**Symptom:** Claude ignores rules you added to `CLAUDE.md`. It uses the wrong code style, skips steps you specified, or behaves as though the file does not exist.

**Cause:** Three common causes: (1) the file is not loading correctly, (2) instructions are too vague, or (3) the file is long enough that the relevant rules are deprioritized.

**Fix:**

First, verify the file is loading:

```
/memory
```

This shows what Claude Code has loaded into context. If `CLAUDE.md` does not appear, the file may be in the wrong location. It must be in the project root directory (where you launched Claude Code) or in `~/.claude/CLAUDE.md` for user-level rules.

If the file is loading but rules are ignored, review the instructions:

- Vague: `"Write clean code"`
- Specific: `"Always use 2-space indentation. Never use var. All functions must have JSDoc comments."`

Keep `CLAUDE.md` under 200 lines. Beyond that, Claude Code may not weight all rules equally. Move project-specific instructions into `CLAUDE.md` and remove anything generic that Claude Code does correctly by default.

---

## 3. Permission prompts on every action

**Symptom:** Claude asks for approval before every file edit, bash command, or tool use. The session feels slow and requires constant intervention.

**Cause:** Claude Code runs in default (cautious) mode, which prompts for confirmation on potentially impactful actions. This is the safe default for new users.

**Fix:**

Press **Shift+Tab** in your terminal to cycle through permission modes. The status bar shows the current mode. Stop at `acceptEdits` to allow file edits without prompting while still asking before bash commands.

For a full bypass (use carefully):

```bash
claude --dangerously-skip-permissions
```

This disables all permission prompts. Do not use this mode in directories with files you cannot afford to lose.

> **Warning:** `--dangerously-skip-permissions` bypasses all safeguards. Only use it in project directories, not in system directories or your home folder root.

---

## 4. Can't find a file Claude created

**Symptom:** Claude reports that it created or modified a file, but you cannot find it in your file explorer or editor.

**Cause:** Claude Code writes files relative to the directory it was launched from. If you launched Claude Code from your home directory (`~/`) but your project is in `~/projects/my-app/`, the file was written to the home directory.

**Fix:**

Check which directory Claude Code is working in:

```bash
pwd
```

Or ask Claude directly:

```
What is your current working directory?
```

If it is not your project folder, exit Claude Code, navigate to the correct folder, and relaunch:

```bash
cd ~/projects/my-app
claude
```

If using VS Code, open the project folder (`File → Open Folder`) before launching the integrated terminal. The terminal inherits VS Code's folder context.

---

## 5. Claude makes the same mistake repeatedly

**Symptom:** You correct Claude ("stop using `var`, use `const`"), it acknowledges and fixes it, but in a new session or later in the same session it reverts to the mistake.

**Cause:** Corrections made in conversation live only in the current context. When the context fills and old messages are dropped, or when you start a new session, the correction is gone. Claude has no memory of what you told it.

**Fix:**

Add the correction to `CLAUDE.md` so it persists across all sessions:

```markdown
## Code conventions
- Always use `const` or `let`. Never use `var`.
- Never use `==`. Always use `===`.
- Destructure objects where possible instead of accessing properties with dot notation.
```

Write corrections as positive rules ("always do X") and explicit prohibitions ("never do Y"). Vague corrections ("be more careful with types") do not produce reliable behavior changes.

After adding to `CLAUDE.md`, run `/memory` to confirm the file has reloaded with the new rule.

---

## 6. Skills not working after install

**Symptom:** After installing a custom skill (command), typing `/skill-name` returns "unknown command" or nothing happens.

**Cause:** Two common causes: (1) skills need to be reloaded after installation, or (2) the skill file was placed in the wrong directory.

**Fix:**

After installing a skill, reload plugins:

```
reload plugins
```

If the skill still does not appear, verify its location:

- User-level skills: `~/.claude/skills/`
- Project-level skills: `.claude/skills/` (in your project root)

Check that the skill file exists:

```bash
ls ~/.claude/skills/
ls .claude/skills/
```

If the file is there and reload did not fix it, try invoking by description rather than slash command:

```
Use the frontend-design skill to scaffold a new component.
```

Claude Code can invoke skills by natural language even when the slash command entry point is not resolving correctly.

---

## 7. Multiple sessions creating file conflicts

**Symptom:** One terminal session's work overwrites another's. A file that one session spent twenty minutes building is gone, replaced by a different version written by the other session.

**Cause:** Two Claude Code sessions editing the same files simultaneously. The last write wins — no merging, no warning.

**Fix:**

Use git worktrees to give each session isolated files:

```bash
# Second session gets its own branch and working directory
claude --worktree feature-auth

# Third session gets another
claude --worktree feature-payments
```

Each session works in its own branch. Changes do not conflict. When all sessions are done, merge in your main session:

```
Merge the feature-auth and feature-payments worktrees. Resolve any conflicts.
```

If you cannot use worktrees right now, enforce manual file separation: explicitly tell each session which files it is allowed to touch and which it must not.

See [Parallel sessions](../power-user/parallel-sessions.md) for full worktree setup.

---

## 8. Claude Code not finding project files

**Symptom:** Claude reports that files you know exist cannot be found, or searches return no results for files you can see in your editor.

**Cause:** Claude Code was launched from a different directory than where your project files live. All file operations are relative to the launch directory.

**Fix:**

Navigate to your project root before launching Claude Code:

```bash
cd /path/to/your-project
claude
```

To confirm Claude Code can see your files after launching:

```
List the files in the current directory.
```

If using VS Code: open the correct folder (`File → Open Folder → select your project root`) before opening the integrated terminal. The terminal will open in that folder automatically.

If your project is deeply nested, you can also pass the path explicitly when launching:

```bash
claude --project /path/to/your-project
```

---

## 9. Usage limits hit unexpectedly

**Symptom:** "Usage limit reached" or "Rate limit exceeded" error appears mid-session.

**Cause:** Usage limits are based on token consumption. Large context windows, many parallel sessions, Opus model selection, and frequent file reads all consume tokens quickly. Hitting limits is more common when running multiple sessions simultaneously.

**Fix:**

Immediate: your limit resets on a schedule (hourly or daily depending on your plan). Wait for reset.

Reduce consumption going forward:

- Run `/clear` more aggressively between task phases — do not carry large contexts when starting new work
- Avoid running more than 2-3 parallel sessions. Token consumption scales with sessions.
- For routine, repetitive tasks (summarizing, formatting, simple edits), use Sonnet instead of Opus. Sonnet is faster and uses fewer tokens.

In your Claude Code settings:

```json
{
  "defaultModel": "claude-sonnet-4-5"
}
```

Switch back to Opus for complex reasoning tasks when usage headroom allows.

---

## 10. Plan mode doesn't show a plan — Claude just starts executing

**Symptom:** You intended Claude to plan before acting, but it jumped straight to making changes.

**Cause:** Two possible causes: (1) plan mode was not enabled — Claude is in default execute mode, or (2) you used the word "plan" in your prompt, which Claude interprets as a loose instruction to plan briefly in its response, not as a request to enter formal plan mode.

**Fix:**

Enable plan mode explicitly by pressing **Shift+Tab** in your terminal until the status bar shows `plan mode on`. In plan mode, Claude presents a full plan and waits for approval before taking any action.

Alternatively, launch Claude Code with plan mode on from the start:

```bash
claude --permission-mode plan
```

After switching to plan mode, restate your task. The new response will be a plan document, not actions.

> **Note:** Saying "before you do anything, write out a plan" or "plan this first" does not activate plan mode. It may prompt Claude to include planning language in its response, but it will still execute. The Shift+Tab toggle or `--permission-mode plan` flag are the only reliable ways to activate true plan mode.

---

## Still stuck?

- Official troubleshooting guide: https://code.claude.com/docs/en/troubleshooting
- Check your `settings.json` for conflicting configurations
- Run `claude --version` to confirm you are on the latest release
- For persistent issues, restart Claude Code completely and start a fresh session
