# Agents and teams

Claude Code can spawn agents to work in parallel — either isolated sub-agents or coordinated agent teams.

---

## Sub-agents

A sub-agent is a separate Claude Code instance that the main session spawns to handle a specific task. It receives one job, completes it, and returns the result to the main session. Sub-agents do not communicate with each other.

### How they work

When Claude determines that a task can be parallelized, it creates one or more sub-agents automatically. Each sub-agent operates in isolation: it has its own context, does its work, and reports back. Think of them as temporary workers hired for a single job — they don't talk to the other workers, they just finish their task and leave.

You do not create sub-agents manually. Claude decides when to use them based on what the task requires.

### When Claude uses sub-agents

Sub-agents typically appear when:

- Researching multiple topics simultaneously (one sub-agent per topic)
- Analyzing several files at the same time
- Running tests while continuing to write code
- Fetching data from multiple sources in parallel

### What to expect in your session

When Claude spawns a sub-agent, you will see output in your terminal similar to:

```
[spawning sub-agent: analyze test coverage]
[spawning sub-agent: search documentation]
```

Each sub-agent completes its task and the main session incorporates the results before continuing.

### Limitations of sub-agents

Because sub-agents are isolated, they cannot coordinate. If you have three sub-agents working on frontend, authentication, and payments respectively, none of them knows what the others are doing. This is fine for truly independent tasks. It becomes a problem when tasks have shared dependencies or overlapping concerns — sub-agents can produce conflicting results.

---

## Agent teams

Agent teams are an experimental extension of the sub-agent model where agents can communicate with each other, mediated by a coordinator agent. This solves the coordination problem that isolated sub-agents cannot handle.

### How agent teams differ from sub-agents

| | Sub-agents | Agent teams |
|---|---|---|
| Communication | None — isolated | Can consult each other |
| Coordinator | Main session | Dedicated coordinator sub-agent |
| Token cost | Standard | Higher (coordination overhead) |
| Use case | Independent parallel tasks | Tasks with shared dependencies |
| Status | Stable | Experimental |

### The problem agent teams solve

Imagine building a web app with three concerns: frontend design, user authentication, and payment integration. With isolated sub-agents, the frontend agent might design a login form that clashes with what the auth agent is building. Neither agent knows about the other.

With an agent team, a coordinator agent manages communication. The frontend agent can ask the auth agent "what endpoints will you expose?" before designing the form. The payment agent can check with the auth agent about session token format. The results are coherent because the agents share information.

### How to enable agent teams

Agent teams must be enabled before use. Ask Claude to enable them:

```
Enable agent teams for me.
```

Claude will add the required configuration to your `settings.json`. You can also add it manually:

```json
{
  "agentTeams": {
    "enabled": true
  }
}
```

### How to invoke an agent team

Agent teams require explicit invocation. You must use the phrase "create an agent team" — vague language will not trigger the feature.

**Correct:**

```
Create an agent team: one for frontend design, one for the newsletter signup form, one for blog research.
```

**Will not work:**

```
Work on the frontend and the newsletter form at the same time.
```

The explicit phrasing is intentional. Agent teams are resource-intensive, and Claude is designed to use them only when you clearly intend it.

### What you see during an agent team run

Claude Code lists the team members and their assigned tasks when the team starts:

```
Agent team initialized:
  - frontend-designer: Build the landing page layout and component structure
  - form-builder: Create the newsletter signup form with validation
  - content-researcher: Research blog topic ideas and draft outlines

Coordinator: managing dependencies and communication
```

As each agent completes work, the coordinator reports progress. When all agents finish, the coordinator synthesizes the results and hands off to your main session.

### The token cost

Coordination has overhead. Every time one agent queries another, tokens are consumed. Agent teams can cost significantly more than a single session or isolated sub-agents for equivalent work.

Use agent teams when the tasks genuinely require coordination. Do not use them because they sound impressive.

### Realistic warning

Agent teams are experimental as of early 2026. Behavior can be inconsistent. For most projects — even fairly complex ones — a single session handles everything adequately. Reach for agent teams when you have hit the actual coordination problem: tasks that failed because agents produced conflicting results.

---

## When to use what

| Scenario | Recommended approach |
|---|---|
| Most tasks | Single session |
| Simple parallel research | Single session (Claude manages internally) |
| Truly independent tasks, want speed | Sub-agents (automatic — just ask Claude to do both things) |
| Tasks with shared dependencies | Agent teams (explicit: "create an agent team") |
| Separate concerns, hands-on control | Multiple sessions with worktrees |
| Experimental, complex coordination | Agent teams |

---

## Related

- [Parallel sessions](./parallel-sessions.md) — manual multi-session approach with git worktrees
- [Custom commands and hooks](./custom-commands-and-hooks.md) — automate workflows within a single session
- [Scheduled tasks](./scheduled-tasks.md) — run Claude Code tasks without being present

## Official docs

- Sub-agents and agent teams: https://code.claude.com/docs/en/sub-agents
