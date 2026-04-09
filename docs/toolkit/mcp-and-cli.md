# MCPs and CLI tools

MCPs and CLI tools both extend Claude Code's reach to external systems — but CLIs are almost always the better choice. Understanding the difference between them will save you time, tokens, and unnecessary setup.

## MCPs

### What MCP is

MCP stands for Model Context Protocol — an open standard created by Anthropic for connecting AI models to external data sources and tools. When you install an MCP, you give Claude Code a direct channel into another application. Claude can then read from and write to that application using natural language, without you needing to copy-paste data back and forth.

### What you can do with MCPs

With the right MCP installed, you can do things like:

- "Create a new Linear ticket for the bug we just found" — Claude creates it with the right title, description, and labels
- "Query the Supabase users table and show me accounts created in the last 7 days" — Claude runs the query and displays results
- "Update the Figma component to match what we built" — Claude pushes changes directly to the design file
- "Add this meeting summary to the project page in Notion" — Claude writes to Notion without you opening a browser

The instruction feels like talking to a colleague who has all the relevant app logins — because that's effectively what's happening.

### Setting up an MCP

Every MCP requires credentials from the external service — usually an API key. Claude Code walks you through the setup process step by step.

The simplest way to start:

```
set up the Notion MCP for me
```

Claude will tell you exactly where to get the API key, what permissions to grant, and how to paste the credentials into Claude Code's configuration. You do not need to edit config files manually.

The full list of official MCPs is in the Claude Code docs:
[https://code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

### Popular MCPs

| MCP | Connects to | Primary use case |
|---|---|---|
| Supabase | Supabase (Postgres) | Query databases, manage auth, inspect tables |
| Stripe | Stripe | Check payments, manage subscriptions, query events |
| Notion | Notion workspaces | Read/write pages, databases, and blocks |
| Figma | Figma files | Read design specs, update components |
| Linear | Linear | Create and update tickets, query project state |
| GitHub | GitHub repositories | Read issues/PRs, comment, manage branches |

> **Note:** MCPs require the external service to have an API and for you to have an account with API access enabled. Some services (like Figma) put API access behind higher-tier plans.

---

## CLI tools

### What a CLI is

A CLI (command-line interface) is a program that runs in the terminal — the same environment where Claude Code runs. Tools like `git`, `npm`, and `python` are CLIs. When Claude Code can call a CLI directly, it runs shell commands exactly the same way you would, with no middleware in between.

### Why CLIs beat MCPs

For services that offer both an MCP and a CLI, the CLI is almost always the better choice:

| | MCP | CLI |
|---|---|---|
| **Protocol overhead** | Goes through MCP translation layer | Direct shell execution |
| **Token efficiency** | ~10x more token-heavy | Up to 90% fewer tokens per operation |
| **Speed** | Slower (extra round-trips) | Faster (runs immediately) |
| **Debugging** | Errors buried in protocol | Errors visible in terminal output |
| **Reliability** | Depends on MCP server staying in sync | Stable — uses the tool's native interface |

The Playwright example makes this concrete. Playwright automates browsers — it can click buttons, fill forms, take screenshots, and scrape content. Both a Playwright MCP and a Playwright CLI exist. The CLI wins every time: it runs faster, uses far fewer tokens, and produces clearer error output when something goes wrong.

### How to install a CLI tool

Tell Claude what you need and let it handle the install:

```
set up the Playwright CLI for me
```

Claude will run the install commands (via `npm`, `pip`, `brew`, or whatever is appropriate for your system), configure any required settings, and confirm when it's ready. It may ask you to approve commands before running them — this is normal.

After installation, the tool is available for Claude to call throughout your session and in future sessions.

### Popular CLI tools

| CLI | What it does | Install prompt |
|---|---|---|
| Playwright | Browser automation — scraping, testing, screenshots | "set up the Playwright CLI for me" |
| Supabase CLI | Manage Supabase projects, run migrations, inspect DB | "set up the Supabase CLI for me" |
| GitHub CLI (`gh`) | Manage issues, PRs, releases from the terminal | "set up the GitHub CLI for me" |
| AWS CLI | Interact with AWS services — S3, Lambda, EC2, etc. | "set up the AWS CLI for me" |

> **Tip:** Many services Claude Code works with have both an MCP and a CLI. If you're unsure which to use, ask: "What's the better way to interact with [service] — MCP or CLI?" Claude will recommend based on your use case.

### When MCPs are still the right call

CLIs don't exist for every service. Some tools — especially newer SaaS products — only expose an API, with no official CLI. In those cases, an MCP is your best option. Notion is a good example: its CLI tooling is minimal, so the Notion MCP is the practical choice for integrating it into your workflow.

---

## Decision guide

Use this table to pick the right integration approach for a given need:

| If you need to... | Use |
|---|---|
| Automate a browser (scrape, test, interact) | Playwright CLI |
| Query or manage a database | Supabase CLI or Supabase MCP |
| Work with GitHub issues and PRs | `gh` CLI |
| Read or write Notion pages | Notion MCP |
| Push/pull Figma design data | Figma MCP |
| Manage AWS infrastructure | AWS CLI |
| Work with a service that has no CLI | MCP for that service |
| Work with a service Claude already knows natively | Neither — just ask Claude directly |

---

## A caution on over-installing

Every MCP and CLI you install adds surface area — more credentials to manage, more potential for conflicts, more configuration to keep up to date.

Install tools when you have a specific, immediate need for them. Don't install the full list of popular MCPs on day one. Start with one, use it until it's part of your workflow, then add the next.

The same applies to CLIs: a terminal with 15 CLI tools configured is harder to debug than one with 3. Less is more.

> **Warning:** Installing many MCPs at once can also increase token usage at the start of each session, since Claude needs to load the context of available tools. Keep your active MCP list lean for best performance.
