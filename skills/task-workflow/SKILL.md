---
name: task-workflow
description: Shared task mechanics for development work - subagent fan-out and dispatch, post-implementation validation, task dependency graphs, falsification checks, and closing existing task workspaces. The workspace lifecycle (create, init, auto-advance, finish, resume) is retired. Use when fanning work out to subagents, validating an implementation, or closing an old workspace.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - AskUserQuestion
  - Task
  - Skill
allowed-prompts:
  - tool: Bash
    prompt: list tmux sessions
  - tool: Bash
    prompt: check tmux session existence
  - tool: Bash
    prompt: kill tmux sessions
  - tool: Bash
    prompt: remove git worktrees
  - tool: Bash
    prompt: create archive tarballs
  - tool: Bash
    prompt: render task dependency graph
  - tool: Bash
    prompt: run project tests
  - tool: Bash
    prompt: run lint and format checks
  - tool: Bash
    prompt: sleep for backoff between retries
version: 2.0.0
---

# Task Workflow Skill

Manages development task workspaces with standardized structure, git worktree management, tmux session orchestration, and GitHub integration.

## Core Concepts

**Workspace Structure**: `~/src/work/<epic-slug>/<task-id>-<task-slug>/`

Each workspace contains:
- **.envrc**: direnv config with Azure PAT and `CLAUDE_CODE_TASK_LIST_ID` for native task tracking
- **DESIGN.md**: Task overview with format `# TASK-ID: Headline` on first line
- **Git worktrees**: Per repository specified
- **Tmux session**: Named `"<task-id>: <headline>"`
- **FEEDBACK.md** (optional): Session friction log — agents append entries when encountering complex commands, missing tool flags, or repeated patterns. See `templates/FEEDBACK.md.tmpl`.

**Metadata Format**:
- Task ID: Short identifier (e.g., `DO-242`, `skills-workflow`)
- Epic: Category slug (e.g., `ad-hoc`, `tooling`, `platform`)
- Slug: 2-3 word concise identifier from headline

**Meta Workspaces** (lightweight kind): `~/src/work/meta/<name>/`

Created via `create-workspace.sh --meta --name NAME [--headline "HEADLINE"] [--repos REPOS]`.
A minimal tracked directory for cases that don't warrant full task-workspace
ceremony — ephemeral background-agent worktree isolation, or an interactive
session's working directory. Gets only a one-line DESIGN.md stub (`# NAME: Headline`,
same format `close-workspace.sh` already parses) and, optionally, a git worktree
per repo on branch `meta/NAME`. No CLAUDE.md, `.envrc`, `.claude/settings.json`,
or tmuxp session is created. `--headline` defaults to `NAME` when omitted. Torn
down the same way as any other workspace via `close-workspace.sh`, and discovered
by the same DESIGN.md scan — no separate tooling needed.

## Operations

The task-workspace lifecycle (create-task, workspace setup, init-workspace, open, list, next-task, start-task, auto-advance, resume, resume-status and finish) was retired under pfeff/agent-os#356: no workspace was created and no goal-tree node dispatched after October 2026, and current work records its results on the PR. Existing workspaces can still be closed with the close operation below.

### 1. Dependency Graph

Renders task dependency relationships as an ASCII diagram or mermaid flowchart.

**When**: User wants to visualize task ordering, blocking relationships, or dependency chains.

**Implementation**: Load `operations/dependency-graph.md` for detailed steps.

**Quick summary**: Runs `render_deps.py` against current workspace's task list. Outputs layered ASCII graph with status icons, or mermaid flowchart with `--mermaid`.

### 2. Validate Implementation

Runs tests and lint checks after task implementation, retrying on failure before proceeding to commit.

**When**: After completing an implementation, before `/commit-changes`. Ensures code quality gates are met.

**Implementation**: Load `operations/validate-implementation.md` for detailed steps.

**Quick summary**: Auto-detects test runner and linter from project config files, executes both. Classifies failures as transient (flakes, timeouts) or permanent (code bugs) via `references/error-classification.md`. Transient errors retry with exponential backoff (`AUTO_ADVANCE_TRANSIENT_RETRIES`, default 3). Permanent errors retry with fix attempts (`AUTO_ADVANCE_MAX_RETRIES`, default 2). Pauses for human input if still failing.

### 3. Workspace Closing

Cleanly tears down a workspace: removes worktrees, kills tmux, archives artifacts.

**When**: Task complete, cleaning up workspaces while preserving history.

**Implementation**: Load `operations/close-workspace.md` for detailed steps.

**Quick summary**: Remove git worktrees, kill tmux session, create tarball archive at `~/src/work/.archive/<epic>/<task>.tar.gz`.

### 4. Falsification Check

Before writing down a synthesis claim about infrastructure state, run the most direct read-only query that would falsify the claim.

**When**: At the synthesis/write boundary — any time the agent is about to assert a fact about infra state in a status update, PR description, Obsidian note, DESIGN.md, or other persisted artifact. Triggered as a sub-routine from caller operations, not on its own.

**Implementation**: Load `operations/falsification-check.md` for detailed steps.

**Quick summary**: State the claim → identify the single most direct read-only falsifying query (authoritative API, not downstream view) → run it and capture output → only write the claim if the query confirms it. Anti-pattern: synthesizing from one evidence path (logs, plan diff, dashboard) without cross-checking the authoritative read-only API. Source: DO-588 stack17 RCA (LL-1 / R1).

## Common Patterns

**Slug Creation**: Extract 2-3 keywords from headline
- "DWH-DBT Scrape Tags failing" → `scrape-tags-failing`
- "Amazon EC2 Instance Retirement" → `ec2-retirement`

**Metadata Extraction**: Always parse DESIGN.md first line for authoritative task-id and headline

**Repository Mapping**: Resolve repo names to paths using `~/.claude/workflows/config/structure.yaml`

**Task Tracking**: Use Claude's native task tools:
- `TaskList` - View all tasks for workspace
- `TaskCreate` - Add new tasks
- `TaskUpdate(status: in_progress)` - Start a task
- `TaskUpdate(status: completed)` - Finish a task

**Task Purpose**: When you encounter something that needs attention but isn't part of the current task, use `TaskCreate` to add it rather than acting on it immediately. This prevents "side quests" that derail focused work. Complete the current task first, then address queued tasks in order.

**Blocker Signal Recognition**: When encountering annotations like `TODO(BUG)`, `TODO(LATER)`, `FIXME(LATER)`, or similar patterns:
1. **Treat as documentation directive**, not action directive
2. Record via `TaskCreate` or add to PLAN.md as appropriate
3. Continue with the current task
4. Do NOT investigate, debug, or fix the flagged issue

These signals indicate the user wants the issue recorded for later, not addressed now.

**Status Symbols**: Use status indicators for clarity:
- ✅ Implemented and verified
- ⏸️ Paused or partially complete
- 🔮 Planned but not started
- ❌ Blocked or abandoned

**Tmux Session Creation**:
> **CRITICAL**: NEVER create tmux sessions manually with `tmux new-session`. ALWAYS use the script below.

```bash
${CLAUDE_PLUGIN_ROOT}/skills/task-workflow/scripts/create-tmuxp-session.sh "<session-name>" <workspace-dir>
```

The script:
- Creates 3 windows: nvim (1), zsh (2), claude (9)
- Starts nvim and claude processes automatically
- Sanitizes session names (colons → hyphens)
- Uses tmuxp for reliable session creation

**Wrong**: `tmux new-session -d -s "DO-361"` (creates only 1 window, no processes)
**Right**: `${CLAUDE_PLUGIN_ROOT}/skills/task-workflow/scripts/create-tmuxp-session.sh "DO-361: headline" ~/src/work/epic/task`

**Repository-Specific Setup**: Some repositories require additional configuration:
- **Dev-Stacks**: Symlink `~/src/{dev.env,testing.tfvars}` into worktree root (required for `task` commands)

See `references/configuration.md` for structure.yaml details.

**Symlink Resolution**: When editing files referenced by `~/.claude/` paths, always resolve via `realpath` first and edit the worktree copy if one exists. This prevents editing the shared symlink target instead of the worktree-specific version.

```bash
# Before editing, resolve the actual path
REAL_PATH=$(realpath ${CLAUDE_PLUGIN_ROOT}/skills/my-skill/SKILL.md)
# If a worktree copy exists, edit there instead
```

See `skills/git/operations/commit.md` for the full symlink resolution pattern.

**Submodule Management**: Repositories with submodules (historically, dotfiles included a cursor-rules submodule) require sync before work:
```bash
git -C <submodule> checkout main && git -C <submodule> pull origin main
```
Risk: Detached HEAD state hides main branch content, causing duplicate work. See `references/workspace-structure.md` for details.

## Permissions

The skill requires these bash commands for workspace management:

| Permission | Commands | Purpose |
|------------|----------|---------|
| list tmux sessions | `tmux list-sessions` | Discover existing sessions |
| check tmux session existence | `tmux has-session -t "<session-name>"` | Verify session before creating |
| kill tmux sessions | `tmux kill-session -t "<session-name>"` | Clean up session on workspace close |
| remove git worktrees | `git worktree remove <path>` | Clean up worktrees on workspace close |
| create archive tarballs | `tar -czf <archive> <dir>` | Archive workspace artifacts |
| render task dependency graph | `${CLAUDE_PLUGIN_ROOT}/skills/task-workflow/scripts/render_deps.py` | Visualize task blocking relationships |
| run project tests | `pytest`, `go test`, `mix test`, `npm test`, `make test`, `cargo test` | Execute project test suite during validation |
| run lint and format checks | `pre-commit run`, `ruff check`, `npx eslint`, `mix format`, `gofmt`, `make lint` | Execute lint/format checks during validation |
| sleep for backoff between retries | `sleep <seconds>` | Exponential backoff delay during transient error retry |

## Quick Reference

**Fan out**: `operations/fan-out.md` with `references/subagent-dispatch.md` for parallel subagent work
**Validate**: Run tests and lint after implementation, retrying transient failures
**Close workspace**: Removes worktrees, kills tmux, archives to tarball; use `--no-archive` to skip archival
**Dependency graph**: Visualize task ordering with ASCII or mermaid output

## Progressive Disclosure

Load only what you need:

**Operations** (load on-demand):
- `operations/close-workspace.md` - Workspace closing and archival
- `operations/fan-out.md` - Parallel subagent fan-out
- `operations/dispatch-task.md` - Single subagent dispatch with structured result
- `operations/archive-workspace.md` - Archive a workspace
- `operations/dependency-graph.md` - Task dependency visualization
- `operations/validate-implementation.md` - Post-implementation test and lint validation
- `operations/session-review.md` - Post-session FEEDBACK.md triage into skill updates, scripts, and tool gaps
- `operations/falsification-check.md` - Refute-first discipline before writing synthesis claims about infra state

**Reference Documentation**:
- `reference.md` - Complete technical reference (all operations)
- `examples.md` - Concrete usage scenarios
- `references/workspace-structure.md` - Workspace layout, .envrc, submodule management
- `references/solution-search.md` - QMD hybrid-search protocol over the Obsidian vault (replaces grep over `docs/solutions/`)
- `references/error-classification.md` - Transient vs permanent error taxonomy for retry decisions
- `references/retry-with-backoff.md` - Exponential backoff algorithm with jitter and escalation format
- `../self-verify/references/bounded-external-waits.md` - Hard-cap + kill-on-stall recipe and `inconclusive` outcome for verify steps stalled on flaky/slow external resources

**Supporting Files**:
- `scripts/` - Shell utilities for workspace operations
- `templates/` - File generation templates

## Scripts

All scripts are in `${CLAUDE_PLUGIN_ROOT}/skills/task-workflow/scripts/`:

- `create-tmuxp-session.sh "<session-name>" <workspace-dir>` - **Required** for tmux session creation
- `list-tasks.sh` - Task discovery and status
- `workspace-locator.sh` - Find workspace by task-id
- `metadata-parser.sh` - Extract DESIGN.md metadata
- `render_deps.py --task-list-id ID [--mermaid]` - Task dependency graph visualization
- `scan-feedback.sh <work_dir> [--verbose]` - Scan workspaces for FEEDBACK.md entries

## Templates

- `templates/DESIGN.md.tmpl` - Task documentation
- `templates/.envrc.tmpl` - Azure PAT and task list ID configuration
- `templates/FEEDBACK.md.tmpl` - Session friction log for command simplification feedback loop
