> **TL;DR** — one copy of the skills in `.agents/skills/`, and a thin, native adapter per agent. Every file is tracked in a lock, so nothing is ever left behind.

Everything uses the **project-level mechanism each agent documents** — no plugins, no user config. The layout follows [ECC](https://github.com/affaan-m/everything-claude-code)'s project install adapters, minus anything that needs a plugin.

```mermaid
flowchart TB
    S[("🧠 .agents/skills<br/>single source of truth")]
    S -->|symlink| CL["🟠 Claude Code<br/>.claude/skills"]
    S -->|symlink| CP["🔵 Copilot<br/>.github/skills"]
    S -->|reads directly| CX["⚫ Codex"]
    S -->|reads directly| CU["🟣 Cursor"]
    S -->|reads directly| GE["🔷 Gemini CLI"]
    S -->|reads directly| AG["🟢 Antigravity"]
    S -->|reads directly| DV["🌊 Devin"]
    L[["🔒 .agents/superpowers.lock<br/>versions · targets · every file"]] -.tracks.-> S
```

## 🧱 The shared foundation

| | |
|---|---|
| 🧠 **Skills** | Real files in `.agents/skills/`. Agents that look elsewhere get symlinks (or copies with `--copy`). |
| 🔒 **Lock** | `.agents/superpowers.lock` records versions, selected agents, options and every file written — so re-runs, `--check` and `--uninstall` touch only those. |
| ✂️ **Managed blocks** | Shared files like `CLAUDE.md` / `AGENTS.md` are edited only between `<!-- superpowers:begin -->` and `<!-- superpowers:end -->`. Your text around it is never touched. |
| 🧬 **JSON merge** | Settings files are merged, keeping your keys (sorted on write; a JSONC original is kept as `.bak`). |

---

## 🤖 Per agent

<details open>
<summary><b>🟠 Claude Code</b></summary>

| Writes | Purpose |
|---|---|
| `.claude/skills/` → `.agents/skills` | Project skills (symlinks are followed) |
| `.claude/agents/` | ECC subagents, as-is |
| `.claude/hooks/` + `.claude/settings.json` | Session start, secret guard, search guard |
| `permissions.deny` → `Read(**/.env)`, … | Native deny rules, hold even without hooks |
| Block in `CLAUDE.md` | Rule + skill table |

The session-start hook loads `using-superpowers` on startup, `/clear` and after compaction — replacing the plugin's hook. The `CLAUDE.md` block still works when hooks don't run.
</details>

<details>
<summary><b>⚫ Codex</b></summary>

| Writes | Purpose |
|---|---|
| `.agents/skills/` | Codex scans it up to the repo root |
| `.codex/agents/*.toml` | Subagents (`name`, `description`, `developer_instructions`) |
| `.codex/hooks/` + `.codex/hooks.json` | Session start, guards on `Bash` |
| Block in `AGENTS.md` | Rule + skill table + `codex-tools.md` mapping |

> [!NOTE]
> Project hooks run only in a **trusted** project, after each hook is approved in `/hooks`. They find the repo root with `git rev-parse`, since they run in the session's directory.
</details>

<details>
<summary><b>🔵 GitHub Copilot</b></summary>

| Writes | Purpose |
|---|---|
| `.github/skills/` → `.agents/skills` | Copilot reads only this folder |
| `.github/agents/` | Subagents as VS Code custom agents |
| `.github/hooks/` | Secret + search guards (CLI, cloud agent, VS Code) |
| Block in `.github/copilot-instructions.md` | Applied to every request |
</details>

<details>
<summary><b>🟣 Cursor</b></summary>

| Writes | Purpose |
|---|---|
| `.agents/skills/` | Cursor reads it, plus `.claude/agents` |
| `.cursor/hooks/` + `.cursor/hooks.json` | Session start; guard on `beforeReadFile` / `beforeShellExecution` |
| `.cursor/cli.json` | `Read()` deny rules for the Cursor CLI |
| `.cursor/rules/superpowers.mdc` | Always-on rule |

> [!NOTE]
> `.cursorignore` is **not** used for secrets — Cursor's docs say terminal and MCP tools ignore it.
</details>

<details>
<summary><b>🔷 Gemini CLI</b></summary>

`.agents/skills/` + `GEMINI.md` importing `using-superpowers` and `gemini-tools.md` — identical to upstream's `GEMINI.md`.
</details>

<details>
<summary><b>🟢 Antigravity</b></summary>

| Writes | Purpose |
|---|---|
| `.agents/skills/`, `.agents/agents/` | Skills and subagents |
| `.agents/rules/superpowers.md` | `always_on` rule + `antigravity-tools.md` |
| `.agents/hooks/` + `.agents/hooks.json` | Session start; guards on `view_file` / `run_command` |

> [!WARNING]
> Not yet verified in the app: Antigravity's docs don't say which directory hooks run in.
</details>

<details>
<summary><b>🌊 Devin (ex-Windsurf)</b></summary>

`.agents/skills/` + `.devin/rules/superpowers.md` (`always_on`). Devin also imports legacy `.windsurf/rules`, so the rule older versions wrote there is removed — otherwise it would load twice. `-t windsurf` still works.
</details>

<details>
<summary><b>🧩 VS Code</b></summary>

`.vscode/extensions.json` — extension recommendations for the agents you picked.
</details>

---

## 🧑‍🤝‍🧑 Subagents

Twelve general-purpose specialists from [everything-claude-code](https://github.com/affaan-m/everything-claude-code) (MIT, license copied to `.agents/licenses/`):

| | | | |
|---|---|---|---|
| 🗺️ `planner` | 🏛️ `architect` | 🔎 `code-reviewer` | 🔐 `security-reviewer` |
| 🧪 `tdd-guide` | 🔧 `build-error-resolver` | 🧹 `refactor-cleaner` | 🕳️ `silent-failure-hunter` |
| 🧾 `pr-test-analyzer` | 🧱 `type-design-analyzer` | ✂️ `code-simplifier` | 💬 `comment-analyzer` |

**Per stack**, detected from the project's manifest files (git's tracked and unignored files, so `node_modules/` never counts), each stack adds ECC's reviewer and build fixer for it, and the ECC skills they refer to:

| Stack | Detected by | Agents | Skills |
|---|---|---|---|
| typescript | `package.json`, `tsconfig.json` | `typescript-reviewer` | `coding-standards` `backend-patterns` `frontend-patterns` |
| react | `react`, `next` or `react-native` in a `package.json` | `react-reviewer` `react-build-resolver` | `react-patterns` `react-testing` `accessibility` |
| vue | `vue` or `nuxt` in a `package.json` | `vue-reviewer` | `vue-patterns` `accessibility` |
| python | `pyproject.toml`, `requirements*.txt`, `setup.py`, `Pipfile` | `python-reviewer` | `python-patterns` `python-testing` |
| django · fastapi | `manage.py`, or the package in a Python manifest | `django-reviewer` `django-build-resolver` · `fastapi-reviewer` | `django-patterns` `django-security` `django-tdd` · `fastapi-patterns` |
| go | `go.mod` | `go-reviewer` `go-build-resolver` | `golang-patterns` `golang-testing` |
| rust | `Cargo.toml` | `rust-reviewer` `rust-build-resolver` | `rust-patterns` `rust-testing` |
| java (spring, quarkus) | `pom.xml`, `.java` files (`build.gradle` alone doesn't count: Android is Kotlin) | `java-reviewer` `java-build-resolver` | `java-coding-standards` (`springboot-patterns`, `quarkus-patterns`) |
| kotlin | `.kt` files, `build.gradle.kts` | `kotlin-reviewer` `kotlin-build-resolver` | `kotlin-patterns` `kotlin-testing` |
| swift | `Package.swift`, `.swift` files | `swift-reviewer` `swift-build-resolver` | `swiftui-patterns` `swift-concurrency-6-2` `swift-protocol-di-testing` `swift-actor-persistence` |
| flutter | `pubspec.yaml` | `flutter-reviewer` `dart-build-resolver` | `flutter-dart-code-review` `dart-flutter-patterns` `accessibility` |
| cpp | `CMakeLists.txt`, `meson.build`, `conanfile`, `vcpkg.json` | `cpp-reviewer` `cpp-build-resolver` | `cpp-coding-standards` `cpp-testing` |
| csharp | `.csproj`, `.sln` | `csharp-reviewer` | `dotnet-patterns` `csharp-testing` |
| php (laravel) | `composer.json` (`artisan`, `laravel/framework`) | `php-reviewer` | (`laravel-patterns` `laravel-security` `laravel-tdd`) |

Pick them by hand with `--stacks go,react` or none with `--stacks none`. The lock records the stacks used, so `--check` reproduces them; a stack the project drops is cleaned up on the next run.

**ECC skills for every project**, know-how Superpowers has no counterpart for: `api-design`, `database-migrations`, `error-handling`, `deployment-patterns`, `docker-patterns`, `e2e-testing`, `codebase-onboarding`. They sit in `.agents/skills` with the others and are listed in each agent's instructions; skip them (and the stacks' skills) with `--no-ecc-skills`.

| Agent | Format |
|---|---|
| Claude Code | As-is in `.claude/agents/` |
| Copilot · Antigravity | `name` + `description` only — Claude model ids and tool names don't exist there |
| Codex | TOML in `.codex/agents/` |
| Cursor · Devin | Read `.claude/agents` themselves |

`tdd-guide` points at Superpowers' `test-driven-development`, `security-reviewer` at `security-audit`. Existing files with the same name are kept unless `--force`. Skip them with `--no-agents`.

---

## ▶️ Running a skill

| Agent | How |
|---|---|
| Claude Code · Copilot · Cursor | `/brainstorming` · `/writing-plans` · `/subagent-driven-development` · `/systematic-debugging` · `/test-driven-development` · `/requesting-code-review` · `/finishing-a-development-branch` |
| Codex | `$brainstorming`, `$writing-plans`, … or pick from `/skills` |
| Gemini · Antigravity · Devin | *"use the brainstorming skill"* — or just describe the task |

> [!TIP]
> You rarely need to call them. The instruction block makes skills **trigger on their own** when the task matches.

Skills replace the older per-agent command formats: Claude Code merged `.claude/commands` into skills, Codex deprecated custom prompts, Cursor and Devin offer migrations, and Antigravity documents "Workflows to Skills".

<details>
<summary><b>🔤 Tool-name mappings & namespaces</b></summary>

Skills are written with Claude Code's tool names. Agents with different tools read upstream's mapping from `using-superpowers/references/`:

- Codex → `codex-tools.md` (via `AGENTS.md`)
- Gemini → `gemini-tools.md` (via `GEMINI.md`)
- Antigravity → `antigravity-tools.md` (via `.agents/rules`)

Claude Code, Cursor and Copilot CLI share Claude Code's tool surface. The other mapping files (pi, hermes, muse) are kept so `.agents/skills` stays identical to upstream.

Upstream skills reference each other as `superpowers:<skill>` (the plugin namespace). Project skills have none, so references are rewritten to `<skill>` on copy.
</details>

<sub>Next: **[[Guards]]** — keeping agents away from your secrets →</sub>
