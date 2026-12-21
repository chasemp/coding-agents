# Coding Agents

Personal, authoritative Claude Code guidance — agents, skills, commands, and
instructions for coding agents across all orgs and projects.

## Layering model

This repo is the **personal layer** (Layer 1). Org, workspace, and project layers add on
top — each concern written once, at the level it belongs; lower layers point up rather
than restating.

```
┌─────────────────────────────────────────────┐
│ Layer 1: Personal (this repo)               │
│ Installed at: ~/.claude/coding-agents/      │
│ Loaded via: ~/.claude/CLAUDE.md @includes   │
├─────────────────────────────────────────────┤
│ Layer 2: Org-specific                       │
│ AlpheusCEF/coding-agents                    │
│ mycelium-agent-framework/coding-agents      │
│ Cloned into project .claude/org-agents/     │
├─────────────────────────────────────────────┤
│ Layer 3: Workspace (optional)               │
│ A meta-repo over sibling repos tracking only│
│ .claude/ + README + .gitignore; its CLAUDE.md│
│ auto-loads for any session under the tree   │
├─────────────────────────────────────────────┤
│ Layer 4: Project                            │
│ Each repo's own CLAUDE.md                   │
└─────────────────────────────────────────────┘
```

**The workspace layer** exists for a directory of independent sibling repos worked by
concurrent agent sessions. The meta-repo version-controls the cross-repo conventions
(session coordination via worktrees and claims, a shared CI shape, item-tracking routing)
without owning any repo's content, and an audit script turns each convention into a
checkable invariant. Every rule carries its recorded why, so future refactors of the
conventions can tell load-bearing from incidental. Live example:
`chasemp/CroftC` — the convention docs in its `.claude/` (COORDINATION, CI-PATTERN,
TRACKING, DEPLOYMENT, DECISIONS, ARCHITECTURE, PATTERN, REPO-GRAMMAR) plus
`bin/workspace-audit.sh`.

## What's here

| Path | Purpose |
|------|---------|
| `CLAUDE.md` | Core TDD, type safety, code style, and workflow guidelines |
| `agents.md` | Agent setup guide, orchestration sequences, and decision tree |
| `user-defaults.md` | Rules for every session under any identity: subagent model, feedback tone, diagrams, progress output |
| `*.md` (root) | Agent definitions (tdd-guardian, py-enforcer, pr-reviewer, etc.) |
| `skills/` | On-demand skill definitions (testing-anti-patterns, hexagonal-architecture, etc.) |
| `commands/` | Slash commands (pr, generate-pr-review, trim-deps) |
| `hooks/` | Programmatic TDD enforcement for Claude Code and git |
| `scripts/` | Repo checks: the phase-plan structure check, the `/audit` shell checks, and their tests |

**Gate:** run `/audit` before each PR and after each merge (the Post-Merge sequence in `agents.md` § Recommended Sequences). Its Check 8
runs `bash scripts/test-check-phase-plan.sh && bash scripts/check-phase-plan.sh && bash scripts/test-audit-checks.sh`;
the hook tests are `for t in hooks/test-*.sh; do bash "$t"; done`. There is no CI.

## Installation

```bash
git clone git@github-personal:chasemp/coding-agents.git ~/git/chasemp/coding-agents
ln -sf ~/git/chasemp/coding-agents ~/.claude/coding-agents
```

Add to `~/.claude/CLAUDE.md`:

```markdown
@coding-agents/CLAUDE.md
@coding-agents/agents.md
@coding-agents/user-defaults.md
```

A config directory other than `~/.claude` (`CLAUDE_CONFIG_DIR`) does not load
`~/.claude/CLAUDE.md`; its own `CLAUDE.md` imports the same three files by absolute path.

The symlink means edits to the working copy are immediately live — no sync step needed.

## TDD enforcement hooks

Prompt-level TDD instructions work most of the time, but Claude can lose them
from context during long sessions. These hooks enforce TDD programmatically —
they fire on tool use events, not natural language, so they cannot be forgotten.

Three tiers of enforcement, from lightest to strictest:

```
┌─────────────────────────────────────────────────────────────────┐
│  Edit guard (real-time nudge)                       [global]    │
│  Fires on: Edit, Write tool calls                               │
│  Prompts for confirmation when editing production code without  │
│  any test file changes in the working tree. Debounced to once   │
│  per 2 minutes so it nudges without nagging.                    │
├─────────────────────────────────────────────────────────────────┤
│  Stop guard (session gate)                          [global]    │
│  Fires on: session completion                                   │
│  Blocks Claude from ending a session when production files      │
│  have uncommitted changes but no test files do.                 │
├─────────────────────────────────────────────────────────────────┤
│  Pre-commit guard (commit gate)                     [per-repo]  │
│  Fires on: git commit                                           │
│  Rejects commits where production files are staged without      │
│  test files. Optionally runs the test suite.                    │
└─────────────────────────────────────────────────────────────────┘
```

**Quick start (edit guard + stop guard):**

```bash
./hooks/install.sh
```

This symlinks the hook scripts into `~/.claude/hooks/` and registers them in
`~/.claude/settings.json`. After install, every Claude Code session in every
repo gets TDD enforcement automatically. No per-repo configuration needed.
Restart Claude Code to activate.

To uninstall: `./hooks/install.sh --uninstall`

**Pre-commit guard (per-repo, opt-in):** For the strictest enforcement,
consuming repos install the git pre-commit hook. See
[hooks/README.md](hooks/README.md) for setup and configuration.

**Opt-out:** Drop a `.notdd` file in any repo root to disable all tiers for
that repo. Useful for repos where TDD enforcement does not apply (scripts,
configs, spikes).

## Recommended external skills

Skills from the [Anthropic Skills Marketplace](https://github.com/anthropics/skills)
that complement this repo's guidance. These are installed globally and
auto-trigger in consuming projects — they don't modify this repo.

| Skill | Trigger | Why |
|-------|---------|-----|
| [claude-api](https://github.com/anthropics/skills/tree/main/skills/claude-api) | Detects `anthropic` / `@anthropic-ai/sdk` / `claude_agent_sdk` imports | Loads current SDK context so Claude works from verified API behavior instead of stale training data. Directly supports the "no assumed behavior" principle in phase-plan. |

**Install:**

```bash
/plugin marketplace add https://github.com/anthropics/skills
```

## Org repos

Org-specific coding-agents repos extend this with org-only content:

- [AlpheusCEF/coding-agents](https://github.com/AlpheusCEF/coding-agents) — release-alph, doc-sync, config-scout
- [mycelium-agent-framework/coding-agents](https://github.com/mycelium-agent-framework/coding-agents) — spore-validator, ring-inspector
