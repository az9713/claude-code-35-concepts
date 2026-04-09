# Choosing your surface

Claude Code runs in five different environments. They all use the same underlying tool and the same AI model — the difference is the wrapper around it. Your choice affects how you see files, how you review changes, and how comfortable you feel while working.

## Quick comparison

| Surface | Best for | Setup effort | File visibility | Recommended for |
|---|---|---|---|---|
| Terminal | Full power, no UI overhead | None (already installed) | None (use `ls` commands) | Experienced developers |
| VS Code (integrated terminal) | Balanced: code editor + file browser + terminal | Low (install VS Code) | Full sidebar | Beginners and intermediates |
| Desktop app | Visual diff review, scheduled tasks | Medium (install app) | Moderate | Users who prefer GUI |
| Web (`claude.ai/code`) | No local setup, quick experiments | None | None (cloud-based) | Trying Claude Code without installing |
| JetBrains IDEs | Already using IntelliJ/PyCharm/WebStorm | Low (install plugin) | Full IDE | JetBrains users |

---

## Terminal

The terminal is where Claude Code was born and where it is most powerful. You get full access to every feature, no abstraction layers, and the fastest interaction speed.

The downside for beginners is that the terminal shows you nothing except text. You cannot see your file structure without running commands. You cannot click to open files. This is fine once you know your way around — but it is a steep starting point if you have never used a terminal before.

Run Claude Code in the terminal by navigating to your project folder and typing:

```bash
cd /path/to/your/project
claude
```

> **Tip:** Graduate to the raw terminal after a few weeks in VS Code. By then, you will be comfortable enough that the lack of GUI does not slow you down.

---

## VS Code (recommended for beginners)

VS Code is a free code editor from Microsoft. It has a file explorer sidebar on the left, a code editor in the center, and an integrated terminal at the bottom. You can see all three panels at once, which makes it much easier to follow what Claude Code is doing.

Running Claude Code inside VS Code's terminal gives you the full power of the tool while keeping your files visible and navigable. This is the recommended starting surface.

### Setting up VS Code with Claude Code

**Step 1: Install VS Code.**

Download from https://code.visualstudio.com and run the installer. Accept all defaults.

**Step 2: Open your project folder in VS Code.**

Open VS Code, go to `File → Open Folder`, and select the folder where you want to work (or create a new empty folder first).

**Step 3: Open the integrated terminal.**

Press `Ctrl+\`` (backtick) on Windows/Linux, or `Cmd+\`` on macOS. A terminal panel opens at the bottom of VS Code. This terminal is identical to a standalone terminal — it runs in your project folder.

**Step 4: Launch Claude Code.**

In the integrated terminal, type:

```bash
claude
```

Press Enter. Claude Code starts and you are ready to work. The file explorer on the left updates in real time as Claude edits files.

**Step 5 (optional): Install the Claude Code VS Code extension.**

Search for "Claude Code" in the VS Code Extensions panel (`Ctrl+Shift+X`). The extension adds additional UI features like inline suggestions and a dedicated sidebar panel.

### What you will see

With Claude Code running in the VS Code terminal, you can:
- Watch files appear and change in the left sidebar as Claude creates them
- Click any file to open it in the editor and read what Claude wrote
- See diffs directly in the editor when Claude modifies existing files
- Run `git diff` or use the VS Code Source Control panel to review changes before committing

---

## Desktop app

The Claude Code desktop app wraps the terminal in a native application with a graphical interface. Its standout features are visual diff review (see exactly what changed line by line in a GUI) and a built-in UI for scheduled tasks.

Download the desktop app from https://claude.ai/download. After installing, open a project folder from the app's interface and start a session. The terminal is still there — the app just adds panels around it.

The desktop app is well-suited if you want to review Claude's changes carefully before accepting them, or if you want to set up scheduled tasks without touching configuration files.

---

## Web (`claude.ai/code`)

The web interface at https://claude.ai/code runs Claude Code entirely in the cloud. Nothing is installed on your machine. You work with cloud-hosted files or connect a GitHub repository.

This surface is useful for:
- Trying Claude Code before committing to a local install
- Working from a computer where you cannot install software
- Sharing a project session with someone else

The web surface has fewer features than the local terminal and cannot access files on your machine. For day-to-day development work, local surfaces are more capable.

---

## JetBrains IDEs

If you use IntelliJ IDEA, PyCharm, WebStorm, GoLand, or another JetBrains IDE, Claude Code integrates directly. Install the Claude Code plugin from the JetBrains Marketplace:

1. Open your IDE and go to `Settings → Plugins → Marketplace`
2. Search for "Claude Code"
3. Install and restart the IDE
4. Authenticate with your Anthropic account when prompted

Claude Code appears as a panel within your existing IDE. You get file context, code suggestions, and the same terminal-based agent — all without leaving your editor.

---

## How to open the VS Code terminal and launch Claude (summary)

This sequence works on every operating system:

```
1. Open VS Code
2. File → Open Folder → select your project
3. Press Ctrl+` (Windows/Linux) or Cmd+` (macOS)
4. Type: claude
5. Press Enter
```

You are now running Claude Code with your project files visible in the sidebar.

---

## Next steps

- [Quickstart](./quickstart.md) — follow a complete hands-on walkthrough from install to first commit
- [Permissions](../core/permissions.md) — understand how to control what Claude Code can do automatically
