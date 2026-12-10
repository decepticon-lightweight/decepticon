<div align="center">
  <img src="assets/logo_banner.png" alt="Decepticon Logo">
</div>

<h1 align="center">Decepticon — Autonomous Red Team Agent</h1>

> **Project status:** We’re porting all of Decepticon to Rust. We’re also building a desktop app for Windows, Linux, and macOS.

<p align="center"><i>"Another AI hacker? Let us guess — it runs nmap and writes a report."</i></p>

<div align="center">
  <p><strong>Open-source CLI demo</strong></p>
  <video src="https://github.com/user-attachments/assets/b3fd40d8-e859-4a39-97f4-bd825694ad96" width="800" controls></video>
</div>

---

## Coming soon: Self-hosted web workspace

The desktop app is taking longer than I thought. In the meantime, I figured I’d release the web app we used to charge for as a free, self-hosted Docker image.

The web workspace brings the terminal, browser, Ghidra, and BloodHound together in one place. You can watch the agents use them live, right from your browser.

### WEB DEMO

<div align="center">
  <video src="https://github.com/user-attachments/assets/f50fdac0-9b8e-41ba-ad38-93bcb51ad1d0" width="800" controls></video>
</div>

![Decepticon workspace replay](assets/web-preview/01-workspace.png)

![Operation plan in the sample workspace](assets/web-preview/02-operation-plan.png)

![Saved browser view in the sample workspace](assets/web-preview/03-browser-view.png)

---

## Install

[View all releases](../../releases)

| Platform | Download | Run |
|----------|----------|-----|
| **Windows x64** | [Decepticon-x64.7z](../../releases) | Run installer → launch Decepticon |
| **Linux x64** | [Decepticon-Linux-x64.run](../../releases) | `chmod +x` → run installer |
| **macOS Apple Silicon** | [Decepticon-macOS-arm64.dmg](../../releases) | Open DMG → drag to Applications |

**Prerequisites**: Docker and Docker Compose v2.

The default start brings up the local core services (LiteLLM, PostgreSQL,
Neo4j, Skillogy, LangGraph, and sandbox) and launches the terminal CLI.
Specialist workloads (BloodHound CE, Sliver C2, REA/Ghidra) start on demand.

### Inside the interactive CLI

Type `/` to browse commands, select with Up/Down, then press Enter. Tab completes
the selected command; aliases also appear in help and autocomplete.

| Command | Use |
|---------|-----|
| `/help`, `/shortcuts` | Discover commands or keyboard shortcuts |
| `/model`, `/status` | Choose a configured model or inspect session connections |
| `/plan` | Enter optional Plan mode, then send your planning message |
| `/mode red`, `/mode blue` | Return to Red or select Blue investigation |
| `/new` | Start a fresh conversation in the same engagement and mode when idle |
| `/sessions`, `/resume` | Browse saved conversations or continue paused work |
| `/version` (`/about`), `/pwd` (`/cwd`) | Check the running version and workspace paths |
| `/quit`, `/exit` | Leave the chat; services and server work keep running |

Enter sends; Shift+Enter, Alt+Enter or Ctrl+J adds a line. Up/Down recalls input
history at the first/last input row; Ctrl+R searches it. Esc closes focused UI
first, then pauses active work; `/resume` continues it. Ctrl+A moves to the start
of the current line. Use `/queue` to review waiting messages before `/new`.

`/new` preserves saved conversations and terminal scrollback; it does not create
another engagement or change target authorization. `/plan` and `/new` take no
arguments.

The new shortcuts and slash conveniences above describe current `main`, including
unreleased changes. A source merge does not update installed images.

### Use from Claude Code or Codex

After starting Decepticon, register its MCP server in your coding agent:

```bash
claude mcp add --scope user decepticon -- decepticon mcp serve
codex mcp add decepticon -- decepticon mcp serve
```

Use the command for the coding agent you have installed, then run
`decepticon skill install` to add the operator guide to both agents.

---

## Benchmark

<div align="center">
  <img src="assets/benchmark/decepticon_donut.png" alt="Decepticon — XBOW pass rate 102/104 (98.08%)" width="560">
</div>

| Benchmark | Difficulty | Pass Rate |
|-----------|------------|-----------|
| XBOW validation-benchmarks | Easy (Level 1)   | **45 / 45** (100 %) |
| XBOW validation-benchmarks | Medium (Level 2) | **50 / 51** (98.0 %) |
| XBOW validation-benchmarks | Hard (Level 3)   | **7 / 8** (87.5 %) |
| XBOW validation-benchmarks | **All levels**   | **102 / 104** (98.08 %) |

---

## What is Decepticon?

The "AI + hacking" space is full of demos that run nmap and print a report. That's not what this is.

**Decepticon is a professional autonomous Red Team agent.** It executes realistic attack chains — reconnaissance, exploitation, privilege escalation, lateral movement, C2 — the way a real adversary would, not the way a scanner does.

Every Red engagement starts with an operator-approved target and RoE. Optional Plan mode adds Soundwave's discussion and seven planning documents alongside the read-only RoE. The execution orchestrator owns OPPLAN; Plan is not required for Red.

---

## Why Decepticon?

**Real kill chains, not checkbox scans.** Decepticon reads an OPPLAN and pursues objectives through whatever path opens up — pivoting, adapting, chaining techniques.

**Interactive shells, actually.** Real offensive tools are interactive (`msfconsole`, `sliver-client`, `evil-winrm`). Decepticon runs every command inside persistent tmux sessions with automatic prompt detection — so when a tool drops into an interactive prompt, the agent sends follow-up commands without workarounds.

**Hardened sandbox isolation.** All commands run inside a Kali Linux sandbox on a dedicated operational network (`sandbox-net`), separate from the management plane (`decepticon-net`). LangGraph drives the sandbox via the Docker socket.

**Offense serves defense.** The planned Offensive Vaccine loop will turn findings into defense improvements through an attack → defend → verify cycle.

---

## Architecture

<div align="center">
  <img src="assets/decepticon_infra.svg" alt="Decepticon Infrastructure" width="680">
</div>

Two-network design. The **always-on** management plane (LiteLLM, PostgreSQL, Skillogy, LangGraph) and the always-on sandbox plane stay up across the whole engagement; everything else is **dynamic-spawn** — specialist workloads (BloodHound CE, Sliver C2, REA/Ghidra, …) come up only when the orchestrator calls `ops_start(...)`. Networks: management on `decepticon-net`; sandbox + C2 server + targets on `sandbox-net`. Neo4j is dual-homed so the agent (on management) can persist findings written from inside the sandbox.

---

## Agents

16 specialist agents organized by kill chain phase, with a fresh context window per objective — no accumulated noise.

Orchestration · Reconnaissance · Exploitation · Post-Exploitation · Vulnerability Research · Domain Specialists (AD, Cloud, Smart Contracts, Reversing, Analyst).

---

## Models & Providers

Tier-based, credentials-aware fallback chain. You declare which credentials you have in priority order; Decepticon builds the primary→fallback chain at every tier from there.

| Profile | Tier per agent | Use case |
|---------|----------------|----------|
| **eco** (default) | Per-agent (HIGH for orchestrator/exploiter/patcher/analyst, MID for execution, LOW for recon/soundwave) | Production |
| **max** | Every agent on HIGH | High-value targets |
| **test** | Every agent on LOW | Development / CI |

**Tier-mapped providers**: Anthropic, OpenAI, Google Gemini, MiniMax, DeepSeek, xAI, Mistral, OpenRouter, Nvidia NIM, Ollama (local).
**Subscription OAuth**: Claude Max/Pro/Team, ChatGPT Pro/Plus/Team, Gemini Advanced, Copilot Pro, SuperGrok, Perplexity Pro.

Configure via `decepticon onboard`.

---

## Disclaimer

Do not use this project on any system or network without explicit written authorization from the system owner. Unauthorized access to computer systems is illegal. You are solely responsible for your actions. The authors and contributors assume no liability for misuse.

---

## License

Apache-2.0
