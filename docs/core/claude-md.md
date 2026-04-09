# CLAUDE.md

CLAUDE.md is the persistent instruction manual for your project — Claude reads it at the start of every session. Anything you put there applies automatically without you having to repeat it in each prompt. Think of it as the standing brief you would give a new developer on day one: here is how we work, here is what we use, here is what matters.

## What belongs in CLAUDE.md

CLAUDE.md is for information that applies across many sessions and many prompts. Good candidates:

- **Coding standards** — indentation, quote style, semicolons, naming conventions
- **Project architecture** — folder structure, which layer owns which concern, module boundaries
- **Build and run commands** — how to start the dev server, run tests, build for production
- **Tech stack decisions** — what libraries are in use and why (prevents Claude from suggesting alternatives that conflict)
- **Review checklists** — things Claude should always check before calling a task done
- **Domain vocabulary** — project-specific terms so Claude uses the right language

## What does not belong in CLAUDE.md

Do not put task-specific instructions in CLAUDE.md. If an instruction only applies to the prompt you are about to send, put it in that prompt. CLAUDE.md is loaded every session — instructions that only apply sometimes create noise and can cause Claude to follow irrelevant rules.

Avoid large reference documents or full API docs. The file is loaded into your context window every session. Bloated CLAUDE.md files eat tokens before you write a single prompt.

## File locations

CLAUDE.md can live in several places. Each location has a different scope.

| Location | Scope | Use case |
|---|---|---|
| `./CLAUDE.md` | Current project | Project standards shared with the whole team via git |
| `./.claude/CLAUDE.md` | Current project (alternate) | Same scope as above, preferred if you want to keep config in `.claude/` |
| `~/.claude/CLAUDE.md` | All projects on this machine | Personal defaults that apply everywhere (preferred editor, general style) |
| `./CLAUDE.local.md` | Current project, personal only | Project-specific prefs you do not want to commit — add to `.gitignore` |
| Managed policy path | Organization-wide | Enforced by an admin for all team members; cannot be overridden |

When multiple files apply, Claude loads all of them. Project-level files take precedence over user-level defaults.

## Creating a CLAUDE.md

The fastest way to create a project CLAUDE.md is the `/init` command:

```bash
/init
```

Claude analyzes your codebase — folder structure, existing config files, package manager, test setup — and writes a CLAUDE.md that reflects what it finds. Review what it generates and edit anything that is wrong or missing before committing it.

You can also write one by hand. Start with the sections that matter most and expand over time. An incomplete CLAUDE.md that is accurate is more useful than a comprehensive one that is stale.

## Writing effective instructions

Specific instructions work. Vague ones do not.

```markdown
# Bad — too vague
Format code nicely.

# Good — specific and actionable
Use 2-space indentation. Single quotes for strings. No semicolons.
Run `npm run lint` before marking any task complete.
```

Use markdown headers to organize sections. Claude can reference them when explaining which rule it is following.

Keep the file under 200 lines. This is a practical limit, not a hard cutoff — but files longer than 200 lines tend to include stale rules, repetitive instructions, and content that belongs in prompts instead. Performance degrades when the file grows too long.

## Path-scoped rules

If you want rules that only apply to certain directories, use the `.claude/rules/` directory. Each file in that directory is a YAML-formatted rule set with a `paths` field in the frontmatter:

```yaml
---
paths:
  - "src/api/**"
---
All functions in the API layer must return explicit error types.
Never use `any` as a return type in API handlers.
Input validation must happen at the boundary before any business logic runs.
```

Rules in `.claude/rules/` only activate when Claude is working on files that match the specified paths. This keeps your global CLAUDE.md clean while still enforcing standards where they matter.

## Importing external files

Use `@path/to/file` syntax to pull in content from another file without duplicating it in CLAUDE.md:

```markdown
# Project standards
@docs/architecture.md
@.claude/rules/api-conventions.md

## Quick reference
Run tests: `npm test`
Start dev: `npm run dev`
```

This is useful when you have existing documentation you want Claude to reference, or when the full rules for a subsystem belong in their own file.

## CLAUDE.local.md for personal preferences

`CLAUDE.local.md` sits alongside `CLAUDE.md` in your project root but is for personal preferences you do not want to push to the repo:

```markdown
# My personal settings for this project
Prefer async/await over promise chains when either would work.
Always show me the test output when running the suite.
```

Add it to your `.gitignore` so it stays local:

```bash
echo "CLAUDE.local.md" >> .gitignore
```

## Common pitfalls

**Too long.** If your CLAUDE.md approaches 400+ lines, Claude's adherence to individual rules drops. Break large rule sets into path-scoped files or use `@imports` to modularize.

**Contradictory rules.** Two rules that conflict with each other ("always use async/await" and "prefer callbacks for performance") cause inconsistent behavior. Audit for contradictions when you add new rules.

**Outdated instructions.** A rule that made sense six months ago may no longer reflect how the project works. Schedule a quick review of your CLAUDE.md when you do major refactors. Stale rules are worse than no rules — they produce confidently wrong behavior.

**Rules that belong in prompts.** "For this task, follow the existing pattern in UserService.js" is a prompt instruction, not a CLAUDE.md rule. Keep the file for standing instructions, not session-specific guidance.

---

Related: [Context window](./context-window.md) | [Mindset](./mindset.md) | [Permissions and plan mode](./permissions.md)
