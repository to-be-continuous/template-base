# template-base

Reusable base harness for repositories driven by coding agents (Antigravity, Pi, Mistral Vibe).

This repository works in two ways:
- As a **GitHub Template repository** for a simple initial copy.
- As a **Copier template** for versioned generation and updates with `copier update`.

## Files Included at the Project Root

| File | Role |
|---|---|
| `AGENTS.md` | Style rules, permissions, `ctx7` usage, and execution guardrails (*ratcheting*) |
| `.agents/goal-template.md` | Structured templates for `/goal` prompts (batch and focused) |
| `.agents/subagent-common.md` | Versioned contract for subagents in worktrees (replaces `/tmp/subagent-common.md`) |
| `lefthook.yml` | Git hook orchestration (`pre-commit`, `pre-push`, silent on success) |
| `.githooks/pre-commit` | Detects secrets, `.env` or key files, and conflict markers in staged files |
| `.githooks/pre-push` | Blocks direct pushes to the default branch |
| `.worktreeinclude` | List of local ignored files (`.env`) to copy into each worktree |
| `scripts/verify.sh` | Verification wrapper that stays silent on success |
| `scripts/new-worktree.sh` | Creates a clean, isolated worktree for each issue |
| `agent-state/issues.json` | State lock that prevents duplicate work between subagents |

## Use with Copier

```bash
# Create a new project
copier copy gh:to-be-continuous/template-base ./my-project

# Apply to an existing project
copier copy gh:to-be-continuous/template-base .

# Update when template-base changes
copier update
```

## Enable Git Hooks (Lefthook)

```bash
# Recommended method (runs pre-commit, pre-push, and lint in parallel)
lefthook install

# Run hooks manually
lefthook run pre-commit
lefthook run pre-push
```

Fallback if `lefthook` is not installed in a minimal environment:

```bash
git config core.hooksPath .githooks
```
