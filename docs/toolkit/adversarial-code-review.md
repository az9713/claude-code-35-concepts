# Adversarial code review

AI models tend to approve their own code. Adversarial review gets you an honest second opinion — one that looks for what's actually wrong, not what's acceptable.

## The problem

When you ask Claude to review code it wrote, it starts from a position of familiarity and implicit ownership. It will find issues — typos, minor inefficiencies, small inconsistencies — but it tends to miss structural problems, questionable architectural decisions, and security gaps. This is not dishonesty; it's bias. The model that produced the code is not well-positioned to challenge its own assumptions.

For non-coders, this problem is acute. You cannot independently assess whether Claude's self-review caught the important things. You're fully dependent on Claude's judgment — and that judgment is compromised when applied to Claude's own output. Adversarial review breaks this dependency.

## Method 1: Second terminal session

The simplest method requires no additional tools. Open a new terminal window alongside your existing one and start a fresh Claude Code session:

```bash
claude
```

Do not describe what you're building or give any background. Go straight to the review:

```
Look at the code in [/path/to/project]. Be adversarial.
Imagine you're a developer who despises AI-generated code —
what's wrong with this? Don't be polite. What would make
you reject this in a code review?
```

The fresh session has no memory of how the code was built, what tradeoffs were made, or why certain decisions seemed reasonable at the time. It reads the code with cold eyes. The absence of context is the point — it's the same advantage a new team member has when they join a project and immediately spot the thing everyone else stopped seeing.

Useful variations on the adversarial framing:

```
Imagine you're a security researcher auditing this for vulnerabilities.
What do you find?
```

```
You're a performance engineer. What in this codebase would you
flag as a bottleneck or an inefficiency?
```

```
Read this as if you're the engineer who has to maintain it in
two years with no documentation. What's unclear, fragile, or likely
to break?
```

Each framing surfaces different categories of problems. Run more than one if the project is complex or the stakes are high.

## Method 2: Codex plugin (OpenAI second opinion)

The Codex plugin routes your review request to OpenAI's model. This produces a genuinely independent second opinion — not just a fresh session of the same model, but a different model with different training, different tendencies, and no shared reasoning with the Claude session that built the code.

**Installing the Codex plugin:**

Paste the Codex plugin GitHub URL into Claude Code and say "install this skill":

```
https://github.com/[codex-plugin-url]

install this skill
```

Claude will install it and confirm. After installation:

```
reload plugins
```

**Running adversarial review:**

```
/codex adversarial-review
```

Or for a standard (still independent) review:

```
/codex review
```

**Access and cost:**

The Codex plugin has a free tier that uses a downgraded model — useful for getting a feel for the workflow. Full-quality review uses OpenAI's current model, which requires a ChatGPT subscription. For critical code, the full-quality tier is worth it.

**Why a different model matters:**

Two Claude sessions share architecture, training data, and behavioral tendencies. They will often agree on the same points and miss the same things. OpenAI's model disagrees with Claude in patterned ways — it has different strengths, different blind spots, and different heuristics for what constitutes clean or risky code. That difference is the value. You're not getting a second Claude; you're getting a second opinion from a different judge.

## When to run adversarial review

Not every change warrants adversarial review — but some do.

Run it after:

- Building a significant new feature (not a minor tweak)
- Completing any code that handles authentication or user sessions
- Writing anything that touches payments, billing, or financial data
- Implementing data storage, access control, or user data handling
- A session where you had to ask Claude to redo something multiple times — that's a signal something may be structurally off

Run it before:

- Sharing code with a client, employer, or collaborator
- Deploying to a production environment for the first time
- Opening a project to external users

Run it whenever:

- Something "feels off" but you can't identify what
- Claude's own review came back unusually clean — suspiciously so
- You're outside your depth and have no other way to get a second opinion

## The mindset

Treat adversarial review as a mandatory step for significant work, not an optional sanity check. The cost is low — 10 to 15 minutes in most cases — and the benefit is catching problems before they become incidents.

The goal is not to find that the code is bad. It's to verify, through a genuinely independent lens, that the code is good. If the adversarial review comes back clean, you have evidence the code holds up to scrutiny. If it surfaces real problems, you found them before they mattered.

> **Tip:** When adversarial review finds something significant, fix it in your original Claude session (which has full context of the build), then run the adversarial review again on the updated code. A second pass after a major fix confirms the fix didn't introduce new issues.
