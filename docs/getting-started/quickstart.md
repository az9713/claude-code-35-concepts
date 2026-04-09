# Quickstart

This guide takes you from a fresh install to a working project in under 15 minutes. You will install Claude Code, build a simple landing page, check your context window, reset it, and make your first git commit. Every step shows you exactly what to type and what to expect in return.

## What you will build

A simple HTML landing page with a headline, subheadline, and call-to-action button — generated entirely by Claude Code from a plain-English prompt.

## Before you start

- Claude Code must be installed. If you have not done this yet, follow the [Installation guide](./installation.md) first.
- You need VS Code installed. Download it free from https://code.visualstudio.com if you do not have it.
- You need Git installed. Run `git --version` to check. If it says "command not found," see the [Installation guide](./installation.md#prerequisites).

---

## Step 1: Create a project folder and open it in VS Code

Create an empty folder for your project. You can do this in File Explorer (Windows) or Finder (macOS), or run these commands in any terminal:

```bash
mkdir my-first-project
cd my-first-project
```

Open VS Code. Go to `File → Open Folder` and select `my-first-project`. VS Code opens with your empty project visible in the left sidebar.

Expected state: VS Code is open, the left sidebar shows an empty folder called `my-first-project`, and the window title shows the folder name.

---

## Step 2: Open the VS Code terminal and start Claude Code

Open the integrated terminal inside VS Code:

- **Windows/Linux:** Press `Ctrl+\``
- **macOS:** Press `Cmd+\``

A terminal panel appears at the bottom of VS Code. Your terminal prompt should show you are inside `my-first-project`. Now start Claude Code:

```bash
claude
```

Expected output:

```
Claude Code v1.x.x
Type your message or /help for commands
>
```

The `>` prompt means Claude Code is ready. You are now in a Claude Code session.

---

## Step 3: Initialise Git

Before asking Claude to do anything, set up Git so you can make commits later. Type this in the Claude Code prompt:

```
initialise a git repository in this folder
```

Expected output (Claude responds, then runs the command):

```
I'll initialise a git repository for you.

> git init
Initialised empty Git repository in /path/to/my-first-project/.git/
```

Git is now tracking this folder. You will see a `.git` folder appear (it may be hidden — that is normal).

---

## Step 4: Try plan mode — ask Claude to build a landing page

Plan mode lets Claude propose what it is going to do before touching any files. This is the best habit to build early. Type:

```
plan: build a simple landing page with a headline, subheadline, and a call-to-action button. Use plain HTML and CSS, no frameworks.
```

Expected output (Claude asks clarifying questions first):

```
Before I start, a few quick questions:

1. What should the headline say?
2. What should the button say and where should it link?
3. Any colour preferences, or should I pick something clean and minimal?

Once you answer these I'll share the full plan.
```

Answer each question. For example:

```
1. "Build faster with AI"
2. Button says "Get started" and links to #
3. Clean and minimal, dark background with white text
```

Claude now shows the full plan:

```
Here's what I'll do:

1. Create index.html with semantic HTML structure
2. Create styles.css with a dark background, centered layout, and responsive design
3. Link the stylesheet in the HTML head

No frameworks, no dependencies — just two files. Ready to proceed?
```

Type `yes` to approve. Claude creates the files. Watch the left sidebar in VS Code — `index.html` and `styles.css` appear as Claude writes them.

---

## Step 5: View the result

Click `index.html` in the VS Code sidebar to open it. You will see the HTML Claude wrote. To view it as a webpage, you have two options:

**Option A (simplest):** Right-click `index.html` in the sidebar and select "Open with Live Server" (requires the Live Server VS Code extension). Your browser opens showing the landing page.

**Option B (no extension needed):** Open File Explorer or Finder, navigate to `my-first-project`, and double-click `index.html`. It opens in your default browser.

You should see a dark-background landing page with your headline, subheadline, and button.

---

## Step 6: Check your context window

The context window tracks how many tokens you have used in this session. Check it now:

```
/context
```

Expected output:

```
Context usage: 8,432 / 1,000,000 tokens (0.8%)
```

The numbers will differ for you, but 0.8% is typical after a short session like this. You have a very large budget remaining. As context fills up over a long session, performance degrades — that is context rot. For now, you are nowhere near the limit. See [Context window and context rot](../core/context-window.md) for the full explanation.

---

## Step 7: Reset the context with /clear

Even though you have plenty of context left, practice resetting now. This is a habit that keeps Claude Code performing well across long work days.

```
/clear
```

Expected output:

```
Context cleared. Starting fresh session.
>
```

The session is back to zero tokens used. Critically, your files are not gone — they are still on disk. Claude Code can re-read them whenever needed. `/clear` only clears the in-memory conversation history, not your files.

> **Note:** Unlike clearing a chatbot conversation, `/clear` in Claude Code does not mean starting from scratch. The project still exists on disk exactly as Claude left it.

---

## Step 8: Make a git commit

A git commit saves a permanent snapshot of your files at this point in time. If anything goes wrong later, you can revert to this commit. Type:

```
git commit this with a meaningful message
```

Expected output:

```
I'll commit the current files.

> git add index.html styles.css
> git commit -m "Add landing page with headline, subheadline, and CTA button"
[main (root-commit) a1b2c3d] Add landing page with headline, subheadline, and CTA button
 2 files changed, 48 insertions(+)
 create mode 100644 index.html
 create mode 100644 styles.css
```

Your code is now saved as a git commit. You can verify it:

```
git log --oneline
```

Expected output:

```
a1b2c3d Add landing page with headline, subheadline, and CTA button
```

That is your save point. Any future changes can be compared against this commit, and you can return to it at any time using `/rewind` or `git checkout`.

---

## What you just did

| Step | Command or action | What it demonstrated |
|---|---|---|
| 1 | Created project folder, opened VS Code | Project setup |
| 2 | `claude` | Starting a session |
| 3 | Asked Claude to init Git | Claude running shell commands |
| 4 | `plan: build a landing page` | Plan mode — proposing before acting |
| 5 | Opened index.html in browser | Reviewing Claude's output |
| 6 | `/context` | Monitoring token usage |
| 7 | `/clear` | Resetting context without losing files |
| 8 | Asked Claude to git commit | Saving a code snapshot |

---

## Where to go next

You have the foundation. Here is a suggested reading order for the next hour:

1. [Permissions](../core/permissions.md) — learn how to let Claude act without constantly asking for approval
2. [Permissions and plan mode](../core/permissions.md) — go deeper on plan mode, the most important habit in Claude Code
3. [CLAUDE.md](../core/claude-md.md) — set up your project's instruction manual so Claude always follows your rules
4. [Context window and context rot](../core/context-window.md) — understand when and why to use `/clear`
5. [Key concepts glossary](../overview/key-concepts.md) — fill in any vocabulary gaps
