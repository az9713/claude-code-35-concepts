# Scheduled tasks and automation

Claude Code can run tasks on a schedule or in response to events — even when you're not at your desk.

---

## Loop: repeat a task in the current session

`/loop` is the simplest form of automation. It repeats a prompt on an interval within your active session.

### Syntax

```
/loop [interval] [prompt]
```

### Example

```
/loop 30m check deployment status and report if anything changed since the last check
```

Every 30 minutes, Claude runs the prompt and reports back. You can leave the terminal open and focus on something else.

### Interval formats

- `30m` — every 30 minutes
- `1h` — every hour
- `15m` — every 15 minutes

### Limitations

| Constraint | Detail |
|---|---|
| Session-based | Terminal must remain open and running |
| Maximum duration | 7 days |
| Computer sleep | Loop pauses if the machine sleeps; resumes on wake |
| Not for overnight runs | If your computer sleeps, the loop stops — use scheduled tasks instead |

### Best use cases

- Monitoring a deployment during a release window
- Polling an API endpoint for a condition to become true
- Watching a build queue during active work
- Checking a third-party service status during an incident

---

## Scheduled tasks: desktop (local)

The Claude Code desktop app includes a Scheduled tab where you can create recurring tasks that run on your machine.

### Setup

1. Open the Claude Code desktop app
2. Click the **Scheduled** tab
3. Click **New scheduled task**
4. Write a prompt describing what you want Claude to do
5. Set the schedule (plain English or cron syntax)
6. Choose **Local**

### Example: morning GitHub summary

```
Prompt: Fetch the open pull requests for my GitHub repos, 
        summarize status and any new comments since yesterday, 
        and save the summary to ~/daily-pr-summary.md

Schedule: Every day at 8:00 AM
Type: Local
```

### Requirements for local tasks

- Claude Code desktop app must be installed and running
- Computer must be on at the scheduled time
- Logged into the same Claude account used to set up the task

Local tasks are straightforward but depend on your computer being available. For anything that needs to run while the computer is off, use cloud scheduled tasks.

---

## Scheduled tasks: cloud (Anthropic-managed)

Cloud scheduled tasks run on Anthropic's servers. Your computer does not need to be on. The task runs on the schedule you set and can notify you or write results somewhere you can access them later.

### How to create cloud scheduled tasks

**Via Desktop app:** Same as local, but choose **Cloud** instead of Local.

**Via claude.ai/code:** Use the `/schedule` command:

```
/schedule every morning at 7am: check GitHub trending in AI/ML, 
pick the 5 most interesting repos, and email me a summary
```

### Best use for cloud tasks

- Overnight reports you want waiting when you wake up
- Daily summaries (PRs, issues, changelogs, market data)
- Recurring content generation (weekly digests, status reports)
- Tasks that need to run on a fixed schedule regardless of your machine state

> **Note:** Cloud tasks have access to the web and to APIs but do not have access to your local filesystem. Any output needs to go somewhere accessible: email, a cloud file, a webhook, or a database.

---

## OS-level automation

For maximum reliability and flexibility, Claude Code can write automation scripts that run through your operating system's native scheduler. These run independently of Claude Code itself.

### The workflow

1. Ask Claude Code to write the script:

```
Write a Python script that fetches the GitHub trending page for AI repos, 
extracts the top 10 results, and emails them to me using my Gmail SMTP settings.
```

2. Claude writes `github-trending-report.py` (or `.ps1`, `.sh`, etc.)

3. Schedule the script at the OS level:

**Windows (Task Scheduler):**

```powershell
# Claude can write this command for you too
schtasks /create /tn "GitHubTrending" /tr "python C:\scripts\github-trending-report.py" /sc daily /st 07:00
```

**Mac/Linux (cron):**

```bash
# Add to crontab via: crontab -e
0 7 * * * python3 /home/user/scripts/github-trending-report.py
```

### Advantages of OS-level scheduling

- Works whether Claude Code desktop is running or not
- Full access to local filesystem and system tools
- Standard scripts you can inspect, modify, and version-control
- No dependency on Anthropic's infrastructure for execution

### When to use this approach

OS-level automation is the right choice when you need the script to use local files, run local tools (like git, docker, npm), or you want the automation to live independently of Claude Code in a CI/CD system.

---

## Triggers: event-driven automation

Triggers are the event-driven equivalent of scheduled tasks. Instead of running on a time interval, they run when something happens.

### Time-driven vs event-driven

| Type | Fires when | Example |
|---|---|---|
| Scheduled | Clock reaches a time | 7am daily report |
| Triggered | An event occurs | PR opened → run code review |

### Claude Code in CI/CD pipelines

Claude Code can be invoked from GitHub Actions, GitLab CI/CD, or any CI system that can run shell commands. This is the most powerful form of trigger-based automation.

**Example: auto-review on PR open**

```yaml
# .github/workflows/claude-review.yml
name: Claude Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Claude Code review
        run: |
          claude --print "Review the changes in this PR. 
          Check for bugs, security issues, and adherence to project conventions. 
          Post a summary as a PR comment."
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

### Webhook triggers

External services (GitHub, Stripe, Linear, Slack) can send webhook events to a server running Claude Code. When the webhook fires, Claude Code runs a defined task.

Common patterns:

- Issue labeled "needs-triage" → Claude drafts a response template
- Deployment completed → Claude checks monitoring and posts status
- New customer signup → Claude personalizes onboarding email draft

### Where to learn more

GitHub Actions integration: https://code.claude.com/docs/en/github-actions

---

## Choosing the right automation

| Need | Use |
|---|---|
| Monitor something while you're working | `/loop` |
| Daily task, computer stays on | Desktop scheduled task (local) |
| Daily task, computer may sleep | Desktop or web scheduled task (cloud) |
| Complex script using local files | OS-level scheduler (Task Scheduler / cron) |
| React to a code event (PR, push, deploy) | GitHub Actions / CI trigger |
| React to an external event (webhook) | Webhook + server running Claude Code |

---

## Related

- [Custom commands and hooks](./custom-commands-and-hooks.md) — event-driven automation within a single session using hooks
- [Remote and discovery](./remote-and-discovery.md) — monitor running tasks from your phone
- [Agents and teams](./agents-and-teams.md) — parallel task execution within a session
