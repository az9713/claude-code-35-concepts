# Skills

Skills are reusable prompt templates that package expert workflows into a single command. Instead of retyping a long, detailed instruction every time you need it, you write it once as a skill and invoke it in seconds. No coding required — a skill is just a markdown text file.

## What a skill is

A skill is a markdown file containing instructions that Claude reads before acting on your request. That's it. There is no code, no scripts, no special syntax beyond standard markdown formatting. The sophistication lives in the quality of the instructions, not in any technical mechanism.

A simplified skill file looks like this:

```markdown
# Frontend design skill

## Purpose
Apply consistent, high-quality visual design when building or updating UI components.

## Instructions
1. Before writing any CSS, analyze the visual hierarchy of the page.
2. Prioritize spacing, contrast ratios, and typographic scale.
3. Use the project's existing design tokens if present. If none exist, define variables at the top of the stylesheet.
4. Output semantic HTML before CSS — structure first, style second.
5. After generating, critique your own output: would this pass a design review?

## Reference standards
- Minimum contrast ratio: 4.5:1 for body text
- Line height: 1.5 for paragraphs, 1.2 for headings
- Touch targets: minimum 44x44px on mobile
```

When you invoke this skill, Claude reads these instructions as authoritative guidance for the current task — the same way a senior designer would give a junior developer a style brief before starting work.

## How to invoke a skill

Three ways, in order of explicitness:

| Method | Example | When to use |
|---|---|---|
| Slash command | `/frontend-design` | When you know the exact skill name |
| Natural language | "use the frontend-design skill" | When you prefer conversational phrasing |
| Auto-detection | *(no invocation needed)* | Claude detects the task matches a skill and applies it automatically |

Auto-detection is real: if you have a `frontend-design` skill installed and you ask Claude to "build the pricing page," Claude will often apply the skill without being asked. Skills with clearly scoped purpose descriptions auto-apply more reliably.

## Installing skills

**Method 1: The `/plugin` marketplace**

Type `/plugin` in Claude Code to open the official skill and plugin discovery interface. Browse by category, preview what each skill does, and install with one click. After installing, run:

```
reload plugins
```

This makes the new skill available immediately without restarting Claude Code.

**Method 2: GitHub URL install**

Paste a GitHub URL pointing to a skill repository directly into the Claude Code chat and say "install this skill." Claude handles the rest — it fetches the file, places it in the right directory, and confirms the install.

```
https://github.com/example/skill-repo

install this skill
```

**Method 3: Manual**

Create a `.md` file in the appropriate skills directory (see [Managing skills](#managing-skills) below) and write your instructions directly. Reload plugins after saving.

## User-level vs project-level skills

| | User-level | Project-level |
|---|---|---|
| **Scope** | All projects on your machine | One project only |
| **Best for** | General-purpose skills you always want | Project-specific workflows and conventions |
| **Stored at** | `~/.claude/skills/` | `.claude/skills/` (in the project root) |
| **Example** | `frontend-design`, `git-commit-style` | `deploy-to-staging`, `database-migration` |
| **Shared with team?** | No — local to you | Yes — committed with the repo |

When both user-level and project-level skills exist with the same name, the project-level skill takes precedence. This lets teams override defaults with project-specific behavior.

## The frontend-design skill as a concrete example

The frontend-design skill is the most commonly cited example in the Claude Code community because the quality difference is immediately visible.

Without the skill, Claude produces functional but generic UI — correct HTML and CSS, but lacking visual polish. Spacing is inconsistent, typography is unstyled defaults, component hierarchy is flat.

With the frontend-design skill active, Claude applies a full design brief before touching any code: it evaluates hierarchy, enforces spacing systems, applies typographic scale, checks contrast, and critiques its own output before finalizing. The output looks like something a designer reviewed.

Install it from the `/plugin` marketplace. Once installed, it applies automatically to frontend tasks or can be invoked explicitly with `/frontend-design`.

## The skill creator

The skill creator is the most powerful skill available. It is a specialized meta-skill — a skill for building, improving, and measuring other skills.

What makes it different from writing a skill manually:

- **A/B testing**: The skill creator runs your new skill against a baseline (no skill) and measures whether it actually improves output quality. You get data, not just intuition.
- **Iteration testing**: When you improve a skill, the skill creator tests the new version against the original version. You know whether your edits helped or hurt.
- **Quantifiable metrics**: It produces scores across dimensions like output consistency, instruction adherence, and quality delta — concrete numbers you can compare across iterations.

When to reach for the skill creator:

> If you find yourself copy-pasting the same multi-step instruction more than twice, open the skill creator and turn it into a skill. Then test it.

Install the skill creator from the `/plugin` marketplace, or paste its GitHub URL into Claude Code and say "install this skill."

## Building custom workflows as skills

Skills are not limited to style guidance — they can encode full multi-step workflows. Each step is an instruction in the skill file. Claude executes them in order.

A YouTube research workflow skill might look like this:

```markdown
# YouTube research skill

## Workflow
1. Fetch the transcript from the provided YouTube URL using the yt-dlp CLI.
2. Search the web for related articles and recent discussion on the video's topic.
3. Open NotebookLM and create a new notebook with the transcript and search results as sources.
4. Produce a structured report: key claims, supporting evidence, counterarguments, open questions.

## Output format
- Executive summary (3 sentences)
- Key claims (bulleted, with timestamps where relevant)
- Supporting / conflicting sources (table: source, position, credibility note)
- Open questions for further research
```

Key features of workflow skills:

- **Sequential steps**: Instructions execute in order. If step 2 depends on step 1, state that dependency explicitly.
- **Sub-skill calls**: A workflow skill can invoke other skills. Write "apply the `frontend-design` skill to any UI output" and Claude will chain them.
- **CLI integration**: Skills can direct Claude to use command-line tools. "Fetch the transcript using yt-dlp" tells Claude to run a CLI tool it knows about — or to ask you to install it if it's missing.

## Identifying candidates for custom skills

A simple test: if you have done the same multi-step thing more than twice, it belongs in a skill.

Signs a workflow is ready to become a skill:

- You copy-paste the same prompt block from a notes file
- You brief Claude the same way at the start of every session on a project
- The task has a consistent structure (fetch → analyze → format → save)
- New team members need to learn "how we do X" — a skill documents it and automates it simultaneously

Workflow candidates: PR review checklists, database migration steps, content publishing pipelines, API integration testing sequences, design-to-handoff workflows.

## The official skill marketplace

Access the marketplace with `/plugin`. It includes:

- Official Anthropic-curated skills
- Community-contributed skills reviewed for quality
- The skill creator and other meta-tools
- CLI and MCP companion skills

Browse by category (design, engineering, research, writing) or search by name. Each listing shows what the skill does, how to invoke it, and any dependencies (CLIs or MCPs it expects to be installed).

## Managing skills

**User-level skills** live at:

```
~/.claude/skills/
```

Each skill is a single `.md` file. The filename becomes the slash command. A file named `frontend-design.md` is invoked with `/frontend-design`.

**Project-level skills** live at:

```
.claude/skills/
```

This directory sits in the root of your project. Commit it to version control to share skills with your team. Anyone who clones the repo gets the skills automatically.

To reload skills after adding or editing a file:

```
reload plugins
```

To list currently installed skills, type `/plugin` and check the installed tab.

> **Tip:** Keep skill files focused. One skill, one purpose. If a skill grows beyond two pages, consider splitting it into a primary skill that calls sub-skills — it is easier to maintain and test each piece independently.
