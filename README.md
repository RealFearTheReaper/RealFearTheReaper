<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="kalgsto - AI Agent Workflows, Developer Tools, and Starfield Engineering" src="assets/header-light.svg" width="100%">
</picture>

I build practical tools that make AI assistants more reliable and everyday developer workflows less painful. Everything here is open source, self-contained, and designed to work out of the box without fragile setup.

My focus sits across three areas: **reusable AI agent skills**, **offline-first browser and terminal tools**, and **Starfield modding utilities** in C++, Rust, and VS Code.

## Reusable AI Agent Skills

**[Shared_AI_Skills](https://github.com/RealFearTheReaper/Shared_AI_Skills)** (`v2.11.0`) is a library of portable `SKILL.md` playbooks for Gemini, Antigravity, Claude Code, Cursor, Windsurf, and any compatible AI assistant. Install the full library or pick one skill in a single command.

```bash
# Install all skills (Antigravity, Claude Code, Cursor, Windsurf, Codex)
npx skills add RealFearTheReaper/Shared_AI_Skills

# Or install one skill at a time
npx skills add RealFearTheReaper/Shared_AI_Skills --skill ui-ux-craft
```

```powershell
# PowerShell 7 (no Node.js needed - copies all skills to ~/.gemini/skills)
git clone --depth 1 https://github.com/RealFearTheReaper/Shared_AI_Skills.git "$env:TEMP\Shared_AI_Skills"
Get-ChildItem -LiteralPath "$env:TEMP\Shared_AI_Skills\skills" -Directory | Copy-Item -Destination "$env:USERPROFILE\.gemini\skills" -Recurse -Force
```

Using Gemini Web? Download the [latest release archive](https://github.com/RealFearTheReaper/Shared_AI_Skills/releases/latest) and upload any skill folder in **Skills Manager**.

| Skill | What It Solves |
| :--- | :--- |
| **`airun-terminal-logger`** | Records exact terminal commands and secret-redacted output before execution so AI agents never miss errors. |
| **`ui-ux-craft`** | Enforces calm dark-first layouts, plain-English entry copy, accessible tooltips, printability, and 6 automated UI checks. |
| **`epistemic-discipline`** | Keeps agents grounded in primary sources, flags unverified claims clearly, and pushes back on flawed assumptions. |
| **`github-repo-publishing`** | Checks public repo hygiene, enforces clean READMEs and SemVer releases, and ships a 1-tap GitHub Actions publisher. |
| **`agent-self-improvement`** | Runs offline reflection audits that turn past mistakes into verified skill and memory updates. |
| **`notebooks-first-research`** | Queries curated reference notebooks before falling back to open web search. |
| **`local-file-drive-collector`** | Gathers local Windows logs and configs into Drive with automatic secret redaction. |
| **`universal-discord-output`** | Formats Discord updates and release notes within strict character limits and clean Markdown. |

For Starfield Creation Engine 2 and xEdit scripting skills, see **[Starfield-AI-Skills](https://github.com/RealFearTheReaper/Starfield-AI-Skills)** (`v1.0.0`).

## Featured Tools & Live Briefings

| Project | Version | What It Does |
| :--- | :--- | :--- |
| **[airun](https://github.com/RealFearTheReaper/airun)** | `v1.0.0` | Wraps PowerShell 7 and Bash/Zsh commands to log exact inputs and redacted outputs to disk before execution. |
| **[Daily Reflection for AI Agents](https://github.com/RealFearTheReaper/daily-reflection-ai-agents)** | `v1.1.0` | Architecture guide showing how to improve everyday AI assistants with offline reflection instead of custom agents. [Read live](https://realfearthereaper.github.io/daily-reflection-ai-agents/). |
| **[AI Cryptanalysis & 2027 PQC Sprint](https://github.com/RealFearTheReaper/ai-cryptanalysis-pqc-2027)** | `v1.3.1` | Daily-updated primary-source briefing separating real AI cryptography news from rumors and tracking 2027 CA cutoffs. [Read live](https://realfearthereaper.github.io/ai-cryptanalysis-pqc-2027/). |
| **[Gemini Full Session Exporter](https://github.com/RealFearTheReaper/Gemini-Full-Session-Exporter)** | `v1.4.0` | Browser userscript that exports full Gemini chats (including thoughts and images) to dark-first HTML, PDF, or JSON with 1-click privacy redaction. |
| **[Discord DOM Scroll Capture](https://github.com/RealFearTheReaper/discord-dom-capture)** | `v2.0.1` | Zero-API browser userscript that captures Discord channels into AI-ready Markdown and searchable offline HTML archives. |

### Ground-Truth MCP Infrastructure

I also maintain a private remote **FastAPI + FastMCP** server on Google Cloud Run. It pairs a SQLite hot index with cold cloud shards and headless Ghidra 12.2 symbols so connected AI agents query verified facts instead of guessing.

## Starfield Modding & VS Code Tools

| Project | Version | What It Does |
| :--- | :--- | :--- |
| **[Starfield-Session-Snapshot](https://github.com/RealFearTheReaper/Starfield-Session-Snapshot)** | `v0.2.1` | Cross-platform Rust tray app that saves compact crash and mod logs when Starfield exits. Works with any setup (MO2, Vortex, Creations, or manual installs). |
| **[Starfield-EquipGuard](https://github.com/RealFearTheReaper/Starfield-EquipGuard)** | `v1.0.0` | SFSE C++ plugin for Starfield `1.16.244.0+` that stops multi-second gear-swap freezes and inventory stutter. |
| **[Starfield-SafeSave](https://github.com/RealFearTheReaper/Starfield-SafeSave)** | `v1.0.0` | SFSE C++ plugin that holds saves briefly until busy Papyrus script bursts finish. |
| **[Starfield-Log-Buttons](https://github.com/RealFearTheReaper/Starfield-Log-Buttons)** | `v1.2.0` | VS Code extension that live-streams `Papyrus.0.log` with status-bar filters and clickable timestamps. |
| **[starfield_plugins-txt_vscodeextension](https://github.com/RealFearTheReaper/starfield_plugins-txt_vscodeextension)** | `v1.2.1` | VS Code extension with color-coded `plugins.txt` highlighting, `Alt+X` toggling, and active mod counters. |
| **[starfield-bat-file-syntax-highlighter](https://github.com/RealFearTheReaper/starfield-bat-file-syntax-highlighter)** | `v1.0.1` | VS Code syntax highlighting for Starfield console batch (`.txt`) files. |

## Core Stack

- **AI & Automation:** Model Context Protocol (FastMCP / FastAPI), Gemini, Google Antigravity, GitHub Actions, Playwright
- **Languages:** PowerShell 7, Python, Rust (`egui` / Tauri v2), C++23 (SFSE / CommonLibSF), JavaScript, HTML/CSS (OKLCH / WCAG 2.2 AA)
- **Data & Analysis:** SQLite, Ghidra 12.2, xEdit / SF1Edit
