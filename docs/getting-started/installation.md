# Installation

Claude Code is a command-line tool. Installing it means putting a program called `claude` on your computer so you can run it from any terminal window. The install takes under two minutes on a good connection.

## Prerequisites

Claude Code requires Node.js to be installed. Node.js is a JavaScript runtime that Claude Code runs on top of. Git is also recommended — it powers the commit, rewind, and worktree features that you will use constantly.

| Prerequisite | Why you need it | How to check if it's installed |
|---|---|---|
| Node.js 18+ | Claude Code runs on Node.js | Run `node --version` in a terminal |
| Git | Commits, rewind, worktrees | Run `git --version` in a terminal |

If either command says "command not found," install the missing prerequisite before proceeding.

### Installing Node.js

Go to https://nodejs.org and download the LTS version. Run the installer. After it finishes, open a new terminal and run `node --version` — you should see something like `v20.11.0`.

### Installing Git

**macOS:** Git comes with Xcode Command Line Tools. Run `git --version` and macOS will prompt you to install it if it is missing.

**Windows:** Download Git for Windows from https://git-scm.com/download/win. Use all default options during install.

**Linux:** Run `sudo apt install git` (Debian/Ubuntu) or `sudo dnf install git` (Fedora).

---

## Install Claude Code

### macOS, Linux, or WSL (Windows Subsystem for Linux)

Open your terminal and run:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

This downloads and runs the official installer. When it finishes, close and reopen your terminal so the `claude` command is available.

### Windows PowerShell

Open PowerShell (search "PowerShell" in the Start menu) and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

`irm` downloads the install script, `iex` executes it. After it finishes, close and reopen PowerShell.

### Windows Command Prompt (CMD)

If you prefer CMD over PowerShell:

```cmd
powershell -Command "irm https://claude.ai/install.ps1 | iex"
```

This runs the PowerShell install command from within CMD.

### Homebrew (macOS)

If you use Homebrew as your package manager:

```bash
brew install claude-code
```

### WinGet (Windows)

If you use WinGet (Windows Package Manager):

```powershell
winget install Anthropic.ClaudeCode
```

---

## What happens after install

The first time you run `claude`, it walks you through a login flow in your browser.

```bash
claude
```

Expected output:

```
Welcome to Claude Code!
Opening browser for authentication...
```

Your browser opens to claude.ai. Log in with your Anthropic account (or create one — a free account is available). After you authorize Claude Code, the browser shows a success message and you return to the terminal. You are now logged in.

Claude Code stores your credentials locally so you only need to do this once per machine.

---

## Verify the installation

After logging in, confirm everything is working:

```bash
claude --version
```

Expected output (version number will vary):

```
Claude Code 1.x.x
```

Then navigate to any folder and start a session:

```bash
cd ~/Desktop
claude
```

Type "hello" and press Enter. Claude should respond in the terminal. If it does, installation is complete and working.

---

## Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| `command not found: claude` | Terminal not restarted after install | Close and reopen your terminal |
| `node: command not found` | Node.js not installed | Install Node.js from nodejs.org |
| Browser does not open for login | Firewall or restricted environment | Run `claude auth login` and follow the manual URL |
| `Permission denied` on macOS/Linux | Missing execute permissions | Run `chmod +x $(which claude)` |
| WinGet install fails | WinGet not updated | Run `winget upgrade --all` first, then retry |

> **Note:** If you are on a corporate machine with software restrictions, ask your IT team to whitelist the Claude Code installer or install via the manual download from https://code.claude.com/docs/en/overview.

---

## Next steps

- [Choosing your surface](./choosing-your-surface.md) — pick where you will run Claude Code day-to-day
- [Quickstart](./quickstart.md) — build your first project in 15 minutes
- Official docs: https://code.claude.com/docs/en/overview
