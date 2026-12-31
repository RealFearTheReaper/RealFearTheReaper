<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="RealFearTheReaper - AI Agent Harnesses, Security Triage, and Developer Tools" src="assets/header-light.svg" width="100%">
</picture>

I build practical tools that keep AI assistants grounded, morning security triage fast, and everyday developer workflows reliable. Open-source repositories here are MIT-licensed, self-contained, and designed to work out of the box without fragile setup.

My work spans **portable AI agent skills**, **live security and CLI/browser tools**, and **Starfield utilities** in C++, Rust, and VS Code.

**Pro Tools & Starter Kits:** [FearTheReaper Storefront](https://fearthereaper.dev) · **Voluntary Tip Jar:** [Support Open-Source & Modding Work on Ko-fi](https://ko-fi.com/realfearthereaper)

## Live Web Consoles & Primary-Source Briefings

Zero-login, zero-tracker operational consoles and primary-source technical briefings built for fast reading and grayscale printing:

| Live Console / Briefing | Access | What It Covers |
| :--- | :--- | :--- |
| **[Security Awareness Dashboard (S.A.D.)](https://fearthereaper.dev/sad/)** | [Open Console](https://fearthereaper.dev/sad/) · [Atom Feed](https://fearthereaper.dev/sad/feeds/break-freeze.atom) | Morning exploitation triage console refreshed every 4 hours across CISA KEV (`BOD 26-04` 72-hour Break-Freeze gate), CISA-ADP SSVC, FIRST EPSS 24-hour deltas, and OSV supply-chain advisories with Plain-English / Technical modes and Stack Lenses. |
| **[AI Cryptanalysis & 2027 PQC Sprint](https://realfearthereaper.github.io/ai-cryptanalysis-pqc-2027/)** | [Read Briefing](https://realfearthereaper.github.io/ai-cryptanalysis-pqc-2027/) · [Repo](https://github.com/RealFearTheReaper/ai-cryptanalysis-pqc-2027) | Primary-source briefing separating verified frontier AI cryptography research from rumors and tracking Q1 2027 ECDSA P-256 CA cutoffs. |
| **[Gated Harness Engineering](https://realfearthereaper.github.io/gated-harness-engineering/)** | [Read Study](https://realfearthereaper.github.io/gated-harness-engineering/) · [`llms.txt`](https://realfearthereaper.github.io/gated-harness-engineering/llms.txt) · [Repo](https://github.com/RealFearTheReaper/gated-harness-engineering) | Empirical 700-paper AI harness audit, 51k+ step telemetry study, counterfactual gates, and Four-Layer Compaction Defense blueprint. |

## Reusable AI Agent Skills

**[Shared_AI_Skills](https://github.com/RealFearTheReaper/Shared_AI_Skills)** is a library of portable, SPDX MIT-licensed `SKILL.md` playbooks that work across any compatible AI assistant—including Gemini, Google Antigravity, Claude Code, Cursor, Windsurf, and Codex.

```bash
# Install the full library or pick a single skill
npx skills add RealFearTheReaper/Shared_AI_Skills
npx skills add RealFearTheReaper/Shared_AI_Skills --skill ui-ux-craft
```

<details>
<summary><strong>Alternative installs — PowerShell 7, Bash, or Gemini Web Skills Manager (no Node.js)</strong></summary>

```powershell
# PowerShell 7 (copies all skills to ~/.gemini/skills)
git clone --depth 1 https://github.com/RealFearTheReaper/Shared_AI_Skills.git "$env:TEMP\Shared_AI_Skills"
Get-ChildItem -LiteralPath "$env:TEMP\Shared_AI_Skills\skills" -Directory | Copy-Item -Destination "$env:USERPROFILE\.gemini\skills" -Recurse -Force
```

```bash
# Bash / Zsh (copies all skills to ~/.gemini/skills)
git clone --depth 1 https://github.com/RealFearTheReaper/Shared_AI_Skills.git /tmp/Shared_AI_Skills
mkdir -p ~/.gemini/skills && cp -r /tmp/Shared_AI_Skills/skills/* ~/.gemini/skills/
```

Using Gemini Web? Download the [latest release archive](https://github.com/RealFearTheReaper/Shared_AI_Skills/releases/latest) and upload any `skills/<skill-name>/` folder in **Skills Manager**.
</details>

| Skill | What It Solves |
| :--- | :--- |
| **`ui-ux-craft`** | Enforces calm dark-first OKLCH layouts, 3-Layer Dual-Audience architecture, Two-Layer Plain-English copy, accessible tooltips, grayscale printability, and 7 automated UI verification gates. |
| **`epistemic-discipline`** | Keeps agents grounded in primary sources, flags `UNVERIFIED` claims explicitly, prevents stale-read clobbers, and enforces the Four-Layer Context Compaction Defense. |
| **`powershell-7-scripting`** | Enforces zero-runtime-error PowerShell 7 (`pwsh` 7.6+) invariants, Thin-PowerShell + Python-Core architecture, and pre-delivery `lint_ps7.py` static analysis. |
| **`airun-terminal-logger`** | Records exact terminal commands and secret-redacted output before execution so AI agents never miss parameter-binding or `Ctrl+C` errors. |
| **`github-repo-publishing`** | Enforces public repo hygiene, SPDX `license:` skill frontmatter, Two-Layer Plain-English READMEs, SemVer releases, and a 1-tap GitHub Actions publisher. |
| **`agent-self-improvement`** | Runs offline reflection audits with `evolution_ledger.json` drift tracking, post-compaction drift checks, Fail-to-Pass promotion gates, and backup-safe skill patching. |
| **`notebooks-first-research`** | Queries curated reference notebooks across native tools, MCP servers, or local `NotebookBridge` FTS5 mirrors before falling back to open web search. |
| **`local-file-drive-collector`** | Gathers local Windows workspace diagnostics and configs into synced drop folders with automatic credential redaction and SHA-256 manifests. |
| **`universal-discord-output`** | Formats Discord updates, changelogs, and release notes within strict character limits and clean Markdown. |

For Starfield Creation Engine 2 and xEdit scripting skills, see **[Starfield-AI-Skills](https://github.com/RealFearTheReaper/Starfield-AI-Skills)**.

## Developer, CLI & Browser Tools

| Project | Surface | What It Does |
| :--- | :--- | :--- |
| **[Gemini Full Session Exporter](https://github.com/RealFearTheReaper/Gemini-Full-Session-Exporter)** | Chrome MV3 · Userscript | Exports full Gemini chats (including thoughts and images) to dark-first HTML, grayscale-ready PDF, or JSON with local privacy redaction, 1-click `[CLEAN-ROOM HANDOFF]` pre-fill, and optional self-destructing hosted shares ([fearthereaper.dev](https://fearthereaper.dev)). |
| **[airun](https://github.com/RealFearTheReaper/airun)** | PowerShell 7 · Bash / Zsh | Write-first terminal wrapper that logs exact commands and secret-redacted outputs to disk before execution for any AI assistant. |
| **[Discord DOM Scroll Capture](https://github.com/RealFearTheReaper/discord-dom-capture)** | Browser Userscript | Zero-API capture tool that exports Discord channels into AI-ready Markdown and searchable offline HTML archives. |

### Cloud & Edge MCP Infrastructure

Alongside local-first tools, I operate a production **SEP-2640 Streamable-HTTP `/mcp`** share endpoint on Google Cloud Run and Cloudflare Workers + KV security telemetry pipelines ([fearthereaper.dev](https://fearthereaper.dev/#mcp-quickstart)), plus a private remote **FastAPI + FastMCP** ground-truth server pairing a SQLite hot index with cold cloud shards and headless Ghidra symbols.

## Starfield Modding, Vortex & VS Code Tools

| Project | Surface | What It Does |
| :--- | :--- | :--- |
| **[Starfield-Session-Snapshot](https://github.com/RealFearTheReaper/Starfield-Session-Snapshot)** | Rust Tray App (`Win` / `Linux` / `macOS`) | Saves compact crash and mod logs automatically when Starfield exits. Works with any setup (MO2, Vortex, Creations, or manual installs). |
| **[Vortex-Fomod-Info-Metadata](https://github.com/RealFearTheReaper/Vortex-Fomod-Info-Metadata)** | Vortex Extension | Populates Name, Version, Author, Category, Source, and Thumbnail directly from FOMOD `info.xml` and `ModuleConfig.xml` archives without extra `Data` folder files. |
| **[Starfield-EquipGuard](https://github.com/RealFearTheReaper/Starfield-EquipGuard)** | SFSE C++23 Plugin | Stops multi-second gear-swap freezes, inventory stutter, and Papyrus spell-cast storms in Starfield. |
| **[Starfield-SafeSave](https://github.com/RealFearTheReaper/Starfield-SafeSave)** | SFSE C++23 Plugin | Briefly holds saves until busy Papyrus script bursts settle, preventing mid-burst save corruption. |
| **[Starfield-Log-Buttons](https://github.com/RealFearTheReaper/Starfield-Log-Buttons)** | VS Code Extension | Live-streams `Papyrus.0.log` with a sidebar, persistent counts, multi-term/regex/exclude filters, and timestamp jumps. |
| **[starfield_plugins-txt_vscodeextension](https://github.com/RealFearTheReaper/starfield_plugins-txt_vscodeextension)** | VS Code Extension | Color-coded `plugins.txt` highlighting, `Alt+X` mod toggling, live active-mod counters, and 1-click file opening. |
| **[starfield-bat-file-syntax-highlighter](https://github.com/RealFearTheReaper/starfield-bat-file-syntax-highlighter)** | VS Code Extension | TextMate syntax highlighting for Starfield console batch (`.txt` and `.sfbat`) scripts without colliding with `plugins.txt`. |

## Core Stack

- **AI, Edge & Automation:** Model Context Protocol (SEP-2640 Streamable-HTTP & FastMCP / FastAPI), Cloudflare Workers & KV, Google Cloud Run, Gemini, Google Antigravity, GitHub Actions, Playwright
- **Languages & UI:** PowerShell 7, Python, Rust (`egui` / Tauri), C++23 (SFSE / CommonLibSF), JavaScript, HTML/CSS (OKLCH / WCAG 2.2 AA)
- **Data & Reverse Engineering:** SQLite (FTS5), Ghidra, xEdit / SF1Edit

## Storefront & Open-Source Tip Jar

- **Pro Tools & Starter Kits:** Hosted CleanRoom Share licenses and agent harness kits are available at **[fearthereaper.dev](https://fearthereaper.dev)**.
- **Voluntary Tip Jar:** Free MIT tools and Starfield mods never gate features—optional zero-perk tips are welcome on **[Ko-fi](https://ko-fi.com/realfearthereaper)**.
