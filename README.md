# krk808

**A performance toolkit for AI coding agents.**

Claude Code, Cursor, Codex, and OpenCode are powerful — but out of the box they forget everything between sessions, repeat the same mistakes, don't enforce testing, and burn through tokens on tasks a cheaper model could handle. krk808 fixes that. It's a drop-in collection of agents, skills, hooks, commands, and rules that make your AI coding assistant reliable, consistent, and cost-effective.

## The Problem

| Without krk808 | With krk808 |
|---|---|
| Agent forgets context every session | Hooks auto-save and restore session state |
| No test discipline — ships untested code | TDD workflow enforced with coverage gates |
| Burns tokens on every task with the most expensive model | Model routing sends simple tasks to cheaper models |
| Writes code first, debugs later | Plan → pre-check → implement → verify pipeline |
| Same mistakes repeated across sessions | Continuous learning extracts and reuses patterns |
| Security issues slip through | Security scanning and secret detection on every edit |

## What You Get

**19 agents** that handle specialized work (planning, code review, TDD, security audit, build fixing, E2E testing, and more).

**95 skills** — reusable workflow knowledge covering TypeScript, Python, Go, Java, Kotlin, Swift, Perl, C++, Django, Spring Boot, React, Docker, deployment patterns, and domain-specific areas.

**49 commands** — slash commands you type directly: `/plan`, `/tdd`, `/code-review`, `/build-fix`, `/e2e`, `/security-scan`, `/verify`, and 42 more.

**Hooks** that run automatically: session persistence, secret detection, auto-formatting, strategic compaction suggestions, and console.log warnings.

**Rules** for 7 languages (TypeScript, Python, Go, Swift, Kotlin, Perl, PHP) plus universal coding standards.

### A Typical Workflow

```
/plan "Add OAuth login"          → planner creates implementation blueprint
/pre-check                       → validates approach before you write code
/tdd                             → enforces test-first development
/code-review                     → catches quality and security issues
/verify                          → runs the full verification loop
```

## Quick Start

```bash
# 1. Clone
git clone https://github.com/gjalabadze/krk808-claude-brain.git
cd krk808-claude-brain

# 2. Install rules for your language(s)
./install.sh typescript          # or: python, golang, swift, kotlin, perl, php
# Multiple: ./install.sh typescript python golang

# 3. Use it
/plan "Add user authentication"
```

That's it. All commands, agents, skills, and hooks are available immediately.

## Cross-Platform Support

| Platform | Status | Config Location |
|---|---|---|
| **Claude Code** | Native (primary target) | Plugin system, `hooks.json` |
| **Cursor** | Full support | `.cursor/` — DRY adapter reuses Claude Code hooks |
| **Codex** | App + CLI | `.codex/` — AGENTS.md + config.toml |
| **OpenCode** | Full plugin | `.opencode/` — plugin events + native tools |

All platforms share the root `AGENTS.md`. Skills, rules, and commands work across all four.

## Key Components

### Agents

Specialized subagents that handle delegated tasks with scoped tools and focused prompts.

| Agent | What it does |
|---|---|
| `planner` | Creates implementation blueprints |
| `architect` | System design decisions |
| `tdd-guide` | Enforces test-first development |
| `code-reviewer` | Quality, security, maintainability review |
| `security-reviewer` | OWASP Top 10 vulnerability analysis |
| `build-error-resolver` | Diagnoses and fixes build failures |
| `e2e-runner` | Playwright end-to-end testing |
| `impact-analyzer` | Predicts impact of changes before implementation |
| + 11 more | Go, Python, Kotlin, database, docs, refactoring... |

### Commands

Slash commands you invoke directly. The most-used:

| Command | Purpose |
|---|---|
| `/plan` | Plan a feature implementation |
| `/pre-check` | Validate approach before coding |
| `/tdd` | Test-driven development workflow |
| `/code-review` | Review code changes |
| `/build-fix` | Fix build errors |
| `/e2e` | Generate and run E2E tests |
| `/verify` | Full verification loop |
| `/security-scan` | Security audit |
| `/learn` | Extract patterns from current session |
| `/skill-create` | Generate skills from git history |

<details>
<summary>All 49 commands</summary>

`/aside`, `/build-fix`, `/checkpoint`, `/claw`, `/code-review`, `/e2e`, `/eval`, `/evolve`, `/go-build`, `/go-review`, `/go-test`, `/gradle-build`, `/harness-audit`, `/instinct-export`, `/instinct-import`, `/instinct-status`, `/kotlin-build`, `/kotlin-review`, `/kotlin-test`, `/learn`, `/learn-eval`, `/loop-start`, `/loop-status`, `/model-route`, `/multi-backend`, `/multi-execute`, `/multi-frontend`, `/multi-plan`, `/multi-workflow`, `/orchestrate`, `/plan`, `/pm2`, `/pre-check`, `/projects`, `/promote`, `/prompt-optimize`, `/python-review`, `/quality-gate`, `/refactor-clean`, `/resume-session`, `/save-session`, `/sessions`, `/setup-pm`, `/skill-create`, `/tdd`, `/test-coverage`, `/update-codemaps`, `/update-docs`, `/verify`

</details>

### Skills

Workflow knowledge organized by domain. Skills are referenced by agents and commands — you don't invoke them directly.

**Core**: TDD workflow, security review, coding standards, verification loops, strategic compaction, eval harness, continuous learning

**Languages**: TypeScript, Python, Go, Java, Kotlin, Swift, Perl, C++

**Frameworks**: Django, Spring Boot, React/Next.js, Ktor, SwiftUI, Compose Multiplatform

**Infrastructure**: Docker, deployment patterns, database migrations, API design, PostgreSQL

**Business**: Article writing, market research, investor materials, content engine

<details>
<summary>Full file tree</summary>

```
krk808/
├── agents/              # 19 specialized subagents
├── commands/            # 49 slash commands
├── skills/              # 95 workflow skills
├── rules/               # Coding rules (common + 7 languages)
├── hooks/               # Trigger-based automations
│   └── hooks.json       # All hook definitions
├── scripts/             # Cross-platform Node.js utilities
│   ├── lib/             # Shared utilities
│   └── hooks/           # Hook implementations
├── contexts/            # Dynamic system prompt contexts
├── mcp-configs/         # MCP server configurations
├── examples/            # Example CLAUDE.md configurations
├── tests/               # Test suite (1193+ tests)
├── .cursor/             # Cursor IDE support
├── .codex/              # Codex app + CLI support
├── .opencode/           # OpenCode plugin support
└── .claude-plugin/      # Plugin manifest
```

</details>

### Hooks

Hooks fire automatically on tool events. Key hooks included:

- **Session persistence** — auto-save/restore context across sessions
- **Secret detection** — blocks secrets (API keys, tokens) from being committed
- **Auto-format** — runs formatters after file edits
- **Console.log warning** — flags debug logging left in code
- **Strategic compaction** — suggests `/compact` at logical breakpoints

Runtime controls:
```bash
export KRK_HOOK_PROFILE=standard          # minimal | standard | strict
export KRK_DISABLED_HOOKS="pre:bash:tmux-reminder"  # disable specific hooks
```

### Rules

Always-follow guidelines, organized by language:

```
rules/
├── common/       # Universal: coding style, git workflow, testing, security
├── typescript/   # TypeScript/JavaScript specific
├── python/       # Python specific
├── golang/       # Go specific
├── swift/        # Swift specific
├── kotlin/       # Kotlin specific
├── perl/         # Perl specific
└── php/          # PHP specific
```

## Token Optimization

Add to `~/.claude/settings.json`:

```json
{
  "model": "sonnet",
  "env": {
    "MAX_THINKING_TOKENS": "10000",
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "50"
  }
}
```

| Setting | Default | Recommended | Impact |
|---|---|---|---|
| `model` | opus | **sonnet** | ~60% cost reduction |
| `MAX_THINKING_TOKENS` | 31,999 | **10,000** | ~70% reduction in thinking cost |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 95 | **50** | Earlier compaction, better quality in long sessions |

Use `/model opus` when you need deep reasoning. Use `/clear` between unrelated tasks. Use `/compact` at logical breakpoints.

## Installation

### Option 1: Plugin (Recommended)

Add to `~/.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "krk808": true
  }
}
```

Then install rules (plugins can't distribute these automatically):

```bash
git clone https://github.com/gjalabadze/krk808-claude-brain.git
cd krk808-claude-brain
./install.sh typescript    # or: python, golang, swift, kotlin, perl, php
```

### Option 2: Manual

```bash
git clone https://github.com/gjalabadze/krk808-claude-brain.git
cd krk808-claude-brain

# Copy what you need
cp agents/*.md ~/.claude/agents/
cp commands/*.md ~/.claude/commands/
cp -r rules/common/* ~/.claude/rules/
cp -r rules/typescript/* ~/.claude/rules/    # pick your stack
```

Add hooks from `hooks/hooks.json` to your `~/.claude/settings.json`. Copy MCP servers from `mcp-configs/mcp-servers.json` to your `~/.claude.json` (replace `YOUR_*_HERE` placeholders with real keys).

## Requirements

**Claude Code v2.1.0+** — check with `claude --version`.

> **Note for contributors:** Do NOT add a `"hooks"` field to `.claude-plugin/plugin.json`. Claude Code v2.1+ auto-loads `hooks/hooks.json` from plugins. Declaring it explicitly causes duplicate detection errors.

## Running Tests

```bash
node tests/run-all.js              # Run all 1193+ tests
node tests/lib/utils.test.js       # Individual test files
```

<details>
<summary><b>FAQ</b></summary>

**How do I check what's installed?**
Run `/help` to see all available agents, commands, and skills.

**My hooks aren't working / "Duplicate hooks file" error**
Do NOT add a `"hooks"` field to `.claude-plugin/plugin.json`. Claude Code v2.1+ auto-loads hooks from plugins.

**Can I use this with a custom API endpoint?**
Yes. krk808 is transport-agnostic. Set `ANTHROPIC_BASE_URL` and `ANTHROPIC_AUTH_TOKEN` for your gateway. See [Claude Code LLM gateway docs](https://docs.anthropic.com/en/docs/claude-code/llm-gateway).

**My context window is shrinking**
Too many MCP servers. Each tool description consumes tokens. Keep under 10 MCPs and 80 tools active. Disable unused ones in project config:
```json
{ "disabledMcpServers": ["supabase", "railway", "vercel"] }
```

**Can I use only some components?**
Yes. Each component is independent. Copy just agents, or just rules, or just commands.

**Does this work with Cursor / Codex / OpenCode?**
Yes. See [Cross-Platform Support](#cross-platform-support). Pre-translated configs ship in `.cursor/`, `.codex/`, and `.opencode/`.

**How do I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md). Fork, add your skill/agent/command, submit a PR.

</details>

## Contributing

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for formats and guidelines.

## License

MIT
