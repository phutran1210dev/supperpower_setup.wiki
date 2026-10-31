> **TL;DR** — two tiny `perl` hooks run before every tool call: one keeps agents out of your secrets, one points them at ripgrep. Installed for Claude Code, Codex, Copilot, Cursor and Antigravity.

```mermaid
flowchart LR
    A["🤖 agent wants to<br/>read / run something"] --> S{"🛡️ secret guard"}
    S -- "touches .env, keys,<br/>credentials…" --> X1["⛔ denied<br/>+ reason"]
    S -- clean --> G{"🔍 search guard"}
    G -- "grep -r / find -name<br/>(and rg exists)" --> X2["↩️ denied<br/>+ the rg command to use"]
    G -- fine --> OK["✅ runs"]
```

> [!CAUTION]
> These are **guardrails, not a sandbox.** Environment variables and indirect access — a script that reads `.env` itself — aren't covered. Keep real secrets out of the repo.

---

## 🛡️ Secret-file guard

`secret-guard.pl` denies any tool call whose **file path** touches a secret, or whose **shell command** names a secret file that exists.

### 🔒 Blocked by default

| Kind | Patterns |
|---|---|
| 🌱 Env files | `.env`, `.env.*` — but **not** `.env.example`, `.sample`, `.template` |
| 🔑 Private keys | `*.pem`, `*.key`, `id_rsa`, `id_ed25519`, … |
| 🎫 Credentials | `credentials`, `secrets.json`, `.npmrc`, `.netrc`, `*.tfvars` |
| 📁 Folders | anything under `.ssh/` or `.aws/` |

### ✅ What still works

The guard is deliberately precise, so it doesn't get in the way of normal coding:

| Action | Result |
|---|---|
| Writing code that mentions `.env` | ✅ allowed — file *contents* aren't checked |
| `rg '\.env' src` | ✅ allowed — search *patterns* aren't checked |
| `cat .env` | ⛔ blocked — names a secret file that exists |
| `cat .env.example` | ✅ allowed — templates are fine |
| Reading `config/.env.local` with the Read tool | ⛔ blocked |

> [!NOTE]
> Claude Code and the Cursor CLI also get **native `Read()` deny rules** for the plainest secrets (`.env`, `.env.local`, `*.pem`, `*.key`, …). These hold even where hooks don't run.

### ✏️ Tune it: `.secretsignore`

Drop a `.secretsignore` in the project root — one glob per line, `!` to allow:

```gitignore
# also block these
config/prod.yaml
*.sqlite

# but allow this test fixture
!fixtures/.env.test
```

Turn the whole guard off with `--no-secret-guard`.

---

## 🔍 ripgrep & the search guard

Every instruction block tells agents to search with [ripgrep](https://github.com/BurntSushi/ripgrep):

| Instead of | Use |
|---|---|
| `grep -rn "TODO" src` | `rg -n "TODO" src` |
| `find . -name "*.ts"` | `rg --files -g '*.ts'` |

🚀 Faster, and it skips `.gitignore`'d noise like `node_modules` — fewer tokens, better answers.

`search-guard.pl` backs that up: shell commands that run `grep -r` or `find -name` / `-path` are denied **with the `rg` equivalent in the message**, so the agent just retries correctly.

**Left alone:** pipes (`… | grep x`), `git grep`, plain `grep PATTERN FILE`, and the agents' built-in search tools. **Nothing is blocked** on a machine without `rg`.

### 📦 Where `rg` comes from

```mermaid
flowchart LR
    A{"rg on PATH?"} -- yes --> U["✅ use it as-is"]
    A -- no --> D["⬇️ download ripgrep 15.2.0<br/>from GitHub releases"]
    D --> V{"SHA-256<br/>matches pin?"}
    V -- yes --> B["📁 .agents/bin/rg<br/>(git-ignored)"]
    V -- no --> W["⚠️ warn, not installed"]
```

Pinned builds: **macOS** (arm64, x86_64) · **Linux** (x86_64, arm64) · **Windows** (x86_64, arm64).

`.agents/bin/` is git-ignored — binaries are per machine, so a teammate without `rg` simply re-runs the bootstrap.

### 🏢 Behind a corporate firewall

```bash
RIPGREP_MIRROR=https://artifacts.example.com/ripgrep/15.2.0 scripts/bootstrap.sh .
```

| Variable | Use |
|---|---|
| `RIPGREP_MIRROR` | Base URL of a mirror of the release files |
| `RIPGREP_SHA256` | Checksum, if the mirror serves a different build |
| `SP_RG_NO_DOWNLOAD=1` | Never download |

Turn ripgrep and the search guard off with `--no-ripgrep`.

<sub>Something blocked that shouldn't be? See **[[FAQ]]** →</sub>
