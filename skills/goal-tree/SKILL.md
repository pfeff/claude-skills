---
name: goal-tree
description: Read and update hierarchical goal trees in the coordinator - tree status, strategic orientation, node status updates, and Jira mapping. Node dispatch to task workspaces is retired. Use when inspecting or updating an existing goal tree through the coord CLI.
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - AskUserQuestion
allowed-prompts:
  - tool: Bash
    prompt: fetch GitHub issues
  - tool: Bash
    prompt: update GitHub issues
  - tool: Bash
    prompt: check git status
  - tool: Bash
    prompt: check workspace state via script
  - tool: Bash
    prompt: query coordinator API via coord CLI
  - tool: Bash
    prompt: update coordinator node status
version: 2.0.0
---

# Goal Tree

Goal trees decompose an objective into goals and tasks, persisted in the coordinator. This skill reads and updates them.

## Retired: node dispatch and project lifecycle

Starting, resuming, executing, dispatching, synthesizing and closing goal-tree projects (start-project, resume-project, execute-tree, dispatch-decision, dispatch-node, dispatch-task-cmd, discuss-dispatch, next-cycle, select-ready, synthesize, close-project, l1-review, branch-management and their scripts) were retired under pfeff/agent-os#356. Leaf nodes were dispatched to task workspaces that ran `/init-workspace` and `/finish`, which are retired too; the last node dispatch was 2026-10-28. Current work runs through cloud Claude threads, the factory kit and review jobs, which record results on the PR. Do not recreate node workspaces or tell anyone to run `/init-workspace`, `/finish` or `/dispatch-task`.

## Layer Model

The goal tree encodes layer ownership via structure. See `references/layer-model.md` for the full reference.

| Structure | Layer | Role |
|-----------|-------|------|
| Tree root | L2 | Objective — what the project delivers |
| Non-leaf node (any depth) | L1 | Decomposition — cycles, phases, sub-goals that organize L0 work |
| Leaf node (any depth) | L0 | Task — implementable leaf |

**Key rule**: leaf-vs-non-leaf determines the layer, not absolute depth. Depth encodes L1 decomposition granularity.

- L2 owns the objective, evaluates L1 cycle outcomes
- L1 owns decomposition, evaluates L0 task outputs (spec-driven evaluation)
- L0 owns implementation

No coordinator schema change is needed — layer is derived from parent_id chain and children presence.

## Core Concepts

**Goal Tree**: Hierarchical decomposition of an objective into goals (decomposable) and tasks (implementable leaves). Persisted via the coordinator API.

**Coordinator as backend**: The `coord` CLI (`scripts/coord`) is the interface. Reads and writes go through it. Env: `COORDINATOR_URL` (default `http://localhost:4000`), `COORDINATOR_TOKEN` (required).

**Bootstrap mode**: When the coordinator is unavailable OR the host opts into the bootstrap backend (`GOAL_TREE_BACKEND=work`), use GOAL.md + TodoWrite for task tracking.

**Environment detection**: Operations should check the environment before selecting a backend. Use `scripts/detect-env.sh` which outputs "work" (bootstrap → GOAL.md) or "personal" (coordinator). See `lib/env-detection.md` for details.

**OODA preambles**: Status and orient operations give narrative summaries of capability/performance/gaps rather than raw data dumps.

## Operations

| Operation | Purpose |
|-----------|---------|
| `operations/status.md` | Observe: capability/performance/gap narrative |
| `operations/orient.md` | Map observations to strategy, surface drift |
| `operations/parse-goal.md` | Query coordinator → structured tree |
| `operations/update-goal.md` | Update node status/results |
| `operations/jira-integration.md` | Jira mapping for tree nodes |

## References

| Reference | Purpose |
|-----------|---------|
| `references/layer-model.md` | Depth-to-layer mapping, layer responsibilities, derivation from coordinator data |
| `references/node-lifecycle.md` | State machine, completion rules, dependency resolution |
| `references/goal-document.md` | GOAL.md format (bootstrap mode) |
| `references/goal-md-format.md` | GOAL.md parsing specification |
| `references/workflow-vs-goal-tree.md` | When to reach for a native `Workflow` (bounded in-session fan-out) vs. goal-tree / L{N} (durable multi-session orchestration) |
| `references/reformulation-direction.md` | Provisional reformulation direction — dispatch-when-ripe (planner/dispatcher), driving moves to the durable driver, rename pending. No behavior change. |
| `docs/native-vs-homebrew-boundary.md` (repo root) | Native↔homebrew KEEP/ADOPT map, Workflow↔goal-tree routing rule, and `/goal` usage (D1–D9) |
| `docs/rollout-capture-discipline.md` (repo root) | Finish gate (DDD step 5b), Obsidian capture discipline, and regression-gate (cutover) criteria for the rollout |

## Scripts

| Script | Purpose |
|--------|---------|
| `scripts/coord` | CLI client for coordinator API |
| `scripts/coord-query.sh` | Formatted coord queries (pending-nodes, node-status, etc.) |
| `scripts/check-workspace-state.sh` | Report clean/dirty/missing per worktree |
| `scripts/workspace-status.sh` | Status with branch and last commit info |
| `scripts/workspace-pr-status.sh` | PR and branch status across workspace repos |
