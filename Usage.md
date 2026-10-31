> **TL;DR** — `scripts/bootstrap.sh .` to set up or update, `--check` in CI, `--uninstall` to leave no trace.

```
scripts/bootstrap.sh [options] [project-dir]
```

`project-dir` defaults to the current directory. The script can live anywhere — just keep the `scripts/` folder together, since `bootstrap.sh` loads the files next to it.

---

## 🎛️ Options at a glance

### Choosing what to set up

| Option | What it does |
|---|---|
| `-t, --targets LIST` | Agents to set up: `claude` `codex` `copilot` `cursor` `gemini` `antigravity` `devin` — or `all`. (`windsurf` = `devin`.) |
| `-i, --interactive` | Always show the agent picker. |
| `-y, --yes` | Never prompt: use `--targets`, or all agents. |
| `--no-agents` | Skip the ECC subagents. |
| `--stacks LIST` | Stacks whose ECC reviewers, build fixers and skills to add: `auto` (default, detected), `none`, or e.g. `typescript,react,go`. |
| `--no-ecc-skills` | Skip the ECC skills (`api-design`, … and the stacks' skills). |
| `--no-secret-guard` | Skip the secret-file guard. |
| `--no-ripgrep` | Don't set up ripgrep or steer agents to it. |
| `--no-code-map` | Skip the codebase-memory code map: no binary, no MCP server, no instruction. |

### Choosing versions

| Option | What it does |
|---|---|
| `-r, --ref REF` | Superpowers tag or branch — default **`v7.0.1`** |
| `--ecc-ref REF` | everything-claude-code tag or branch — default **`v2.2.3`** |
| `-s, --source PATH` | Use a local Superpowers checkout instead of cloning |
| `--ecc-source PATH` | Use a local ECC checkout instead of cloning |

### Everything else

| Option | What it does |
|---|---|
| `--copy` | Copy skills instead of symlinking (Windows) |
| `-f, --force` | Overwrite existing skill folders / agent files with the same name |
| `-v, --verbose` | List every file written |
| `--check` | Exit 1 if generated files differ from a fresh run (CI) |
| `-u, --uninstall` | Remove everything the bootstrap added |
| `-h, --help` | Show the help |

---

## 🧩 Picking agents

Without `-t`, in a terminal, you get a picker:

```
? Which AI agents should Superpowers be set up for?
  ↑/↓ move · space select · a all/none · enter confirm · q quit
 ❯ ◉ Claude Code (in project)
   ◉ Codex (CLI / IDE) (detected)
   ◯ GitHub Copilot (VS Code / CLI)
   ...
```

- **`(in project)`** — already set up here; preselected.
- **`(detected)`** — installed on this machine; preselected.
- No terminal and no `-t`? Every agent is set up.

> [!IMPORTANT]
> **Re-runs sync the project to your selection.** Deselect an agent and its files are removed — only the files the bootstrap wrote. Because agents already in the project are preselected, a teammate who doesn't use Cursor won't wipe the team's Cursor setup by accident.

---

## 📺 What you'll see

In a terminal: the logo, numbered stages with timings, a live download bar for ripgrep, an overall progress bar, and a summary with numbered next steps.

```
 [1/7] fetch     superpowers v7.0.1 @ 2ce8aa1         ✓  1.2s
 [2/7] skills    15 skills → .agents/skills           ✓  0.1s
 [3/7] agents    14 subagents · ECC v2.2.3 @ c05b2d6  ✓  0.9s
 [4/7] ripgrep   ████████████░░░░  76%  3.0/4.0 MB    …
```

Piped, in CI, with `NO_COLOR` or `TERM=dumb` — the same stages as plain, grep-friendly log lines:

```
superpowers bootstrap v7.0.1 (ECC v2.2.3, rg 15.2.0) -> /home/ci/my-app
[1/7] fetch    ok  1.2s  superpowers v7.0.1 @ 2ce8aa1
[2/7] skills   ok  0.1s  15 skills -> .agents/skills
...
ready in 4.8s: 2 tools, 15 skills, 14 subagents, 0 warnings
```

Warnings and errors always go to **stderr**. Add `-v` to list every file written.

---

## ⬆️ Updating

Versions are pinned so every teammate writes byte-identical files. To move forward:

```bash
scripts/bootstrap.sh --ref v7.1.0 --ecc-ref v2.3.0 .   # a specific release
scripts/bootstrap.sh --ref main --ecc-ref main .       # bleeding edge
```

Review the diff, commit it. The versions in use are recorded in `.agents/superpowers.lock`.

---

## ✅ CI with `--check`

`--check` replays the setup on a copy — same agents, same options, read from the lock — and compares. It **exits 1** and lists the differing files when someone hand-edited a managed file, deleted one, or the files came from an older script.

```yaml
# .github/workflows/superpowers.yml
name: superpowers
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: scripts/bootstrap.sh --check .
```

```
  ! CLAUDE.md
  ! .claude/settings.json
[3/3] compare  warn  0.1s  2 files differ
out of date — re-run: scripts/bootstrap.sh -t claude,codex --ecc-ref v2.2.3 .
```

---

## 🧹 Uninstalling

```bash
scripts/bootstrap.sh --uninstall .
```

Removes the skills, subagents, hooks, guards and instruction blocks it added — using the lock to know exactly which files are its own. Your own skills, agents and the rest of shared files like `CLAUDE.md` stay put.

---

## 👥 For teammates

Commit the generated files — nothing to install per machine. Then, once:

| Agent | One-time step |
|---|---|
| 🟠 Claude Code | Trust the folder when prompted, so the hooks run |
| ⚫ Codex | Trust the project, then approve the hooks in `/hooks` (again whenever they change) |
| 🔍 ripgrep | Not on your PATH? Re-run the bootstrap to get it in `.agents/bin/` — or agents fall back to `grep`/`find` |

Hooks run with `bash` and `perl` (Git Bash on Windows).

---

## 🪟 Windows

Run from **Git Bash**. If symlinks aren't available (they need Developer Mode or admin), add `--copy` — skills are then copied into `.claude/skills` and `.github/skills` instead of linked.

---

## 🌍 Environment variables

| Variable | Effect |
|---|---|
| `RIPGREP_MIRROR` | Base URL serving ripgrep release files — for networks that block GitHub |
| `RIPGREP_SHA256` | Expected checksum when the mirror serves a different build |
| `SP_RG_NO_DOWNLOAD` | Never download ripgrep |
| `CODEBASE_MEMORY_MIRROR` | Base URL serving codebase-memory release files |
| `CODEBASE_MEMORY_SHA256` | Expected checksum when that mirror serves a different build |
| `CODEBASE_MEMORY_INSTALL_DIR` | Where code map binaries live (default `~/.codebase-memory`). The wrapper reads it at run time, so set it where your agents run too |
| `NO_COLOR` | Plain log output |
| `COLUMNS`, `LINES` | Override the detected terminal size |

<sub>Next: **[[Agents]]** — what lands in your repo →</sub>
