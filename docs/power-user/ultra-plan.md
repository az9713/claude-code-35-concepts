# Ultra Plan

Ultra Plan opens a cloud-based planning session in your browser with a richer interface for reviewing and refining complex plans.

---

## What it is

Ultra Plan is an enhanced version of plan mode that runs in the cloud via claude.ai. Instead of generating a plan in your terminal and immediately executing it, Ultra Plan opens an interactive browser session where you can review the plan in detail, leave comments on specific sections, and approve or revise before any code is written.

It is particularly useful for complex projects where the plan itself deserves careful scrutiny — where a wrong architectural decision in the plan would cost hours of rework later.

---

## How to launch

In your Claude Code terminal session, type `/ultraplan` and describe what you want planned:

```
/ultraplan Build a multi-tenant SaaS dashboard with user authentication, 
billing integration, and a role-based permission system.
```

Claude will confirm and ask if you want to open a browser session. Say yes. A claude.ai planning session opens in your browser and begins generating the plan.

---

## The interface

The browser interface provides capabilities that the terminal cannot:

**Inline comments:** Click on any section of the plan to leave a text comment. Use this to question an assumption ("why REST here instead of GraphQL?"), add a constraint Claude didn't know about ("we already have an auth system — don't plan to build one"), or flag a concern before execution begins.

**Emoji reactions:** React to sections with emoji to quickly communicate approval, concern, or a question without writing a full comment. This is particularly useful when reviewing a long plan and you want to mark sections to revisit.

**Real-time evolution:** The plan updates as agents work on it. You can watch sections fill in and comment as they appear — you do not need to wait for the entire plan to complete before giving feedback.

### Multiple agents under the hood

Ultra Plan appears to use multiple agents working on different sections of the plan simultaneously, based on observable behavior (parallel section completion, different writing styles in different plan sections). Anthropic has not formally confirmed this architecture, and it may change as the feature evolves.

---

## After plan completion

When the plan is finished and you are satisfied with it, you have three options:

| Option | What happens | When to use |
|---|---|---|
| Implement on the web | Claude executes the plan in a cloud environment (claude.ai) | You want cloud execution, no local setup |
| Send back to terminal → new session | Plan is ported to your terminal; context window is cleared and fresh session begins with the plan | Long planning sessions that consumed a lot of context; you want a clean implementation start |
| Send back to terminal → current session | Plan is ported to your current session; context is preserved | Shorter sessions; you want continuity with conversation history |

"Send back to terminal → new session" is the most common workflow for large projects. Planning is expensive in tokens; starting implementation with a clean context window prevents early context rot.

---

## When to use Ultra Plan

Use Ultra Plan when:

- The project is complex enough that a bad plan would cause significant rework
- You want to give detailed feedback on the plan before a single line of code is written
- You are planning a new feature and need to think through architecture before committing to an approach
- You want to avoid burning your local context window on planning — reserve it for execution

### When not to use Ultra Plan

- Simple tasks where a standard prompt is sufficient
- Quick fixes or small features where plan mode (Shift+Tab) already gives you what you need
- When you need to stay in the terminal (no browser available, headless environment)

Regular plan mode (Shift+Tab in your terminal) is faster and entirely appropriate for most planning needs. Ultra Plan is for the cases where the plan itself is the hard part.

---

## Status

Ultra Plan was released recently and the interface is still evolving. Features and behavior may change. Check the official docs for the latest: https://code.claude.com/docs/en/ultraplan

> **Tip:** If Ultra Plan is unavailable in your region or plan tier, standard plan mode (Shift+Tab) provides similar plan-before-execute behavior within your terminal session.

---

## Related

- [Agents and teams](./agents-and-teams.md) — cloud-based agent coordination during execution
- [Scheduled tasks](./scheduled-tasks.md) — run plans on a schedule without being present
- [Remote and discovery](./remote-and-discovery.md) — monitor plan execution from your phone
