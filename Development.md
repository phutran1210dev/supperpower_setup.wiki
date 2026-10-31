> **TL;DR** — plain Bash 3.2 + core Perl, one file per agent, an offline test suite. `scripts/tests/run.sh` before every change.

## 🗂️ Layout

```
scripts/
├── superpowers.sh        options, agent picker → cmd_install / cmd_check / cmd_uninstall
├── lib/
│   │  terminal output
│   ├── ui.sh             PRETTY, colors, widths, fit/gradient/tilde (depends on nothing)
│   ├── pipeline.sh       header logo, [n/N] stages, bars; log / ok / warn / die
│   │  helpers
│   ├── files.sh          managed blocks (any markers), templates
│   ├── json.sh           json_edit: JSON/JSONC merge in perl
│   ├── fetch.sh          git clone, checkout_version, download + sha256 (fetch_release)
│   ├── lock.sh           .agents/superpowers.lock: read, snapshot, write, run_options
│   │  what gets set up
│   ├── skills.sh         fetch Superpowers, .agents/skills, claim_skill, instruction blocks
│   ├── security.sh       security-audit + /release-audit skills
│   ├── agents.sh         ECC subagents (.claude, .github, .codex, .agents), ECC_AGENTS
│   ├── stacks.sh         stack detection, stack agents + ECC skills
│   ├── ripgrep.sh        rg on PATH, or a pinned, verified binary in .agents/bin
│   ├── codemap.sh        codebase-memory binary, wrapper, index, MCP entry per agent
│   ├── mcp.sh            MCP server entries (JSON configs, Codex TOML block)
│   ├── hooks.sh          session-start hook, secret guard, search guard, deny rules
│   ├── targets.sh        agent list, labels, detection, target_setup / target_teardown
│   ├── legacy.sh         migration from the first .superpowers/ layout
│   │  modes
│   ├── install.sh        cmd_install / cmd_uninstall and the summary
│   ├── check.sh          cmd_check (CI drift detection)
│   └── picker.sh         interactive agent picker (uses targets.sh)
├── targets/              one file per agent: setup_<agent> + teardown_<agent>
│   └── claude.sh codex.sh copilot.sh cursor.sh gemini.sh antigravity.sh devin.sh
├── templates/            copied into the project: hooks, codebase-memory wrapper, skill, agent
└── tests/
    ├── run.sh            entry: environment, then every test_* in cases/, in order
    ├── helpers.sh        check / check_not, bootstrap, json and guard helpers
    ├── fixtures.sh       fake Superpowers / ECC / security-audit checkouts, fake codebase-memory
    ├── cases/            one file per area: install, guards, output, check, ripgrep, security, codemap, ecc, layers
    ├── layers.pl         fails on a call to a lower lib layer or a call cycle (new lib? add it to its table)
    └── vt.pl             terminal emulator for the screen tests
```

| Rule | Why |
|---|---|
| **Bash 3.2**, `set -euo pipefail` | It's what macOS ships |
| **Core Perl only** | JSON, timing and text width — no Node, no CPAN |
| `lib/` and `targets/` sourced **alphabetically** | Load order is predictable |
| **Layers, no cycles**: a lib calls its own layer or the ones above, never below, and nothing calls round in a loop | Each file can be read (and tested) with only what's above it |
| **One home per fact**: lock format in `lock.sh`, downloads in `fetch.sh`, "is this skill ours" in `claim_skill` | A change lands in one place |

---

## 🔄 How a run works

```mermaid
sequenceDiagram
    autonumber
    participant U as 🧑‍💻 user
    participant B as bootstrap.sh
    participant G as GitHub
    participant P as 📁 project
    U->>B: scripts/bootstrap.sh -t claude,codex .
    B->>G: clone Superpowers @ ref · sparse-clone ECC agents/
    B->>P: .agents/skills (rewrite superpowers:<skill> → <skill>)
    B->>P: subagents per agent
    B->>G: ripgrep release (if rg missing) + SHA-256 check
    loop each selected agent
        B->>P: setup_<agent>: links · hooks · guards · managed block
    end
    B->>P: teardown_<agent> for deselected ones
    B->>P: write .agents/superpowers.lock
    B-->>U: ✦ Ready + next steps
```

| Piece | Behavior |
|---|---|
| 🔒 **Lock** | Lists versions, targets, options and every file written. Drives re-run cleanup, `--uninstall` and `--check`. |
| ✂️ **Managed blocks** | Markdown edited only between `<!-- superpowers:begin -->` / `<!-- superpowers:end -->` |
| 🧬 **JSON merge** | perl `JSON::PP`, keeps existing keys, accepts JSONC (original → `.bak`) |
| 🪝 **Session-start hooks** | One script, emits the field each harness reads: `hookSpecificOutput.additionalContext`, `additional_context`, `injectSteps` |
| 🧳 **Migration** | Old layouts (`.superpowers/`, plugin entries, shared `.agents/hooks/`, `.github/instructions/superpowers.instructions.md`) are cleaned up automatically |

---

## 🧪 Tests

```bash
scripts/tests/run.sh          # everything
scripts/tests/run.sh guard    # one group
```

- 🔌 **Offline:** fake Superpowers and ECC checkouts, a fake `rg`, a local HTTP server for the download.
- 📺 **Screen tests:** terminal output is replayed through `tests/vt.pl` at several sizes — tests assert on what a person would actually *see*, wrapping and scrolling included.
- Needs only `bash`, `perl`, `git`.

---

## ➕ Adding an agent

1. **Create** `scripts/targets/<name>.sh` with `setup_<name>` and `teardown_<name>`.
2. **Register** it in `scripts/lib/targets.sh`: `ALL_TARGETS`, label, summary, detection.
3. **Code map:** add `cm_setup_<name>` / `cm_teardown_<name>` in `scripts/lib/codemap.sh` (its MCP config).
4. **Test** it in `scripts/tests/cases/` (a new `test_*` function is picked up on its own) — including an uninstall that leaves nothing behind.

> [!TIP]
> Use the agent's **documented project-level** mechanism only. If it needs a plugin, marketplace or anything under `~`, it doesn't belong here.
