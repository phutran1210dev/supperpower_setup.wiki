<div align="center">

<h1>⚡ superpowers · bootstrap</h1>

<p><b>One playbook for every AI coding agent.</b><br>
One command — every agent on your team gets the same skills, the same guardrails, the same fast search.</p>

<p>
<img alt="Superpowers v7.0.1" src="https://img.shields.io/badge/superpowers-v7.0.1-8b5cf6">
<img alt="ECC v2.2.3" src="https://img.shields.io/badge/ECC-v2.2.3-f59e0b">
<img alt="ripgrep 15.2.0" src="https://img.shields.io/badge/ripgrep-15.2.0-22c55e">
<img alt="bash + perl" src="https://img.shields.io/badge/needs-bash%20%C2%B7%20git%20%C2%B7%20perl-64748b">
<img alt="project-local" src="https://img.shields.io/badge/install-project--local%20only-0ea5e9">
</p>

<sub>Claude Code · Codex · GitHub Copilot · Cursor · Gemini CLI · Antigravity · Devin</sub>

</div>

---

## ✨ Why this exists

Your team uses three different AI agents, each with its own config folder, its own idea of "skills", and no idea that `.env` is off-limits. This bootstrap fixes that in one run:

| | |
|---|---|
| 🧠 **Same playbook** | [Superpowers](https://github.com/obra/superpowers) skills — *brainstorming*, *writing plans*, *TDD*, *systematic debugging*, *code review* — wired into every agent the way that agent expects. |
| 🏠 **Project-local only** | No plugins, no marketplaces, nothing in `~/.claude` or `~/.codex`. Works on locked-down company laptops. |
| 🤝 **Commit once, share forever** | Teammates clone the repo and they're set up. Nothing to install per machine. |
| 🛡️ **Safe by default** | Agents can't read `.env`, private keys or cloud credentials, and are steered to `rg` instead of slow `grep -r`. |
| 📌 **Pinned & checkable** | Fixed versions; `--check` fails CI the moment generated files drift. |

## 🚀 60-second start

```bash
scripts/bootstrap.sh ~/code/my-app     # pick agents, watch the pipeline
git add -A && git commit -m "chore: set up superpowers"
```

Then ask your agent *"Let's build a todo app"* — it reaches for the right skill on its own.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420}}}%%
flowchart TB
    U(["<b>scripts/bootstrap.sh</b>"])
    F["<b>Fetch</b><br/>Superpowers v7.0.1 · ECC v2.2.3"]
    K["<b>.agents/skills</b> + ripgrep"]

    A1["Claude Code"]
    A2["Codex"]
    A3["Copilot"]
    A4["Cursor · Gemini · Antigravity · Devin"]

    G["<b>Guards</b><br/>secrets blocked · grep → rg"]
    D(["<b>git commit</b> — team ready"])

    U --> F --> K
    K --> A1 & A2 & A3 & A4
    A1 & A2 & A3 & A4 --> G
    G --> D

    classDef edge stroke-width:2px
    class U,D edge
```

## 📚 Pages

| | Page | Read it when… |
|---|---|---|
| 🧭 | **[[Usage]]** | you want every flag, CI setup, updating or uninstalling |
| 🤖 | **[[Agents]]** | you wonder *exactly* which files land in your repo for each agent |
| 🛡️ | **[[Guards]]** | an agent was blocked, or you want to tune what counts as a secret |
| ❓ | **[[FAQ]]** | something didn't work the way you expected |
| 🛠️ | **[[Development]]** | you want to hack on the bootstrap itself or add a new agent |

> [!TIP]
> Short on time? The README has the quick start; this wiki has the *why* and the *how exactly*.
