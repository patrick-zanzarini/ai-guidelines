---
name: council
description: >-
  Experimental cross-model orchestrator-implementer workflow for T3 Code where
  2 or 3 models plan independently, debate long-term tradeoffs, and hand off
  implementation. Strictly opt-in: activate ONLY when the user explicitly
  requests the council workflow, blind multi-model planning, or invokes
  `/council` or `$council`. Never activate automatically for ordinary planning
  or coding tasks.
---

# Council Workflow (Experimental, Opt-In Only)

Activate this skill **only** when the user explicitly opts in (for example, by invoking `/council`, `$council`, or asking for the council workflow / blind multi-model planning). Do not use this workflow as the default for normal tasks.

## Mandatory Read

Before starting Phase 0, read both reference files relative to this skill directory:

1. [references/protocol.md](./references/protocol.md) — full phase rules, blindness guarantees, `light`/`skip` paths, adaptive debate gate, density rules, safe recovery, and telemetry.
2. [references/brief-templates.md](./references/brief-templates.md) — prompt templates for all child `delegate_task` calls.

Also follow the active repository's `AGENTS.md` and the shared guidelines in `<AI_GUIDELINES_ROOT>/AGENTS.md` when present (resolve `<AI_GUIDELINES_ROOT>` from the consuming repository's `AGENTS.md` reference, the real path of this skill's parent repository, or the user's global instruction file).

## Defaults And Overrides

| Setting | Default | Override Example |
| --- | --- | --- |
| **Orchestrator** | Current model running the main T3 Code thread | Switch model in T3 Code before starting |
| **Implementer** | `Claude Opus 5.5` (`claudeAgent`, `claude-opus-5-5`, `effort: high`). If the Orchestrator is already `Claude Opus 5.5`, default to `Gemini 4 Neon` (`antigravity`, `gemini-4-neon`, `thought_level: high`) with an explicit notice. | `Implementer: Sol 6.2 high` or `impl=codex:gpt-6.2-sol:high` |
| **Effort On Swap** | Always pass `high` explicitly if the user omits effort (never rely on provider defaults such as Codex `low` or Claude `medium`) | `Implementer: Sol 6.2 xhigh` |
| **Depth** | `full` on explicit invocation (triage can suggest `light` or `skip` for smaller tasks) | `depth=full`, `depth=light`, `depth=skip` |
| **Optional 3rd Model** | None (2-model default, zero overhead) | `advisor=Sol 6.2 high` (critic/tie-breaker only) or `planner3=Sol 6.2 high` (full 3-way blind plan + debate) |
| **Round Gate** | Soft cap `2`, progress-gated extension up to hard ceiling `4`, per-decision stagnation stop (counts Round 1) | `max_rounds=6` or `max_rounds=1` |
| **Execution Thread** | On user approval, start a new top-level T3 Code thread (`create_threads`, `interactionMode: "default"`) for implementation & verification so the planning thread stays plan-only | `same_thread=true` or `"implement in this thread"` |
| **Draft Storage** | `<repo-root>/.ai/artifacts/council/<YYYY-MM-DD>_<slug>_<short-id>/` (must be Git-ignored; otherwise use a shared-readable folder **outside** the repo) | User-specified shared-readable path |

## Invocation Examples

- Claude / Antigravity / T3 Code:
  - `/council Redesign the ECS inventory storage for zero-allocation hot loops`
  - `/council impl=codex:gpt-6.2-sol:xhigh max_rounds=6 Optimize chunk meshing memory layout`
- Codex:
  - `$council Refactor the save-file migration pipeline`
- Plain text (any provider):
  - `Use council. Implementer: Sol 6.2 high. Task: Refactor the save-file migration pipeline.`
  - `Use council depth=light. Task: Add retry backoff to the API client.`
  - `Use council planner3=Sol 6.2 high. Task: Design the multiplayer state sync architecture.`
  - `Use council advisor=Sol 6.2 high. Task: Optimize voxel chunk meshing.`

## Quick Execution Sequence

1. **Triage first (`depth=full|light|skip`):** If `depth=skip` (or triage recommends `skip` and the user agrees), exit this skill immediately and use the normal single-model workflow without calling `orchestrator_capabilities`.
2. **Resolve capabilities:** Call `orchestrator_capabilities` once in this thread. Match the requested Implementer `providerInstanceId`, `model`, and explicit `target.options` (`high` if omitted). Verify `canRunChildTask` / `canRunCrossProviderChildTask`. Stop and report if T3 tools or the requested model are unavailable; never substitute silently.
3. **Discover once (`shared/fact-pack.md`):** Inspect the codebase read-only, record a content-aware workspace baseline (`HEAD`, `git status --porcelain`, and diff/untracked content hash), and write a neutral, fact-only `shared/fact-pack.md`. Resolve blocker product questions with the user before Phase 2.
4. **Plan:**
   - **`full`:** Check the seeded-context guard. Freeze `a/plan-a.md` (with `A-D#` IDs and SHA-256 hash) **before** ending the launch turn or before launching `delegate_task(mode="async", role="design")` for `b/plan-b.md` (`B-D#`, Template 1)—plus `c/plan-c.md` (`C-D#`) in parallel if `planner3=` was requested. Each plan includes its main recommendation plus any viable **Alternative Options Considered** with meaningfully different pros and cons. Never pass another planner's private folder (`a/`, `b/`, `c/`) during blind planning. End turn and wait for wakeup (never poll). On routine partial parallel wakeups (one sibling finished while another is still running), verify success from the brief reply, send a 1-line acknowledgment, and end the turn without reading the draft file yet; act immediately only on failure, timeout, question, or missing output.
   - **`light`:** Write `a/plan-a.md` (with `A-D#` IDs and viable alternatives), then launch a fresh `delegate_task` with Template 2B (Single-Plan Critique) targeting `b/critique-b.md` (if `planner3=` or `advisor=` was set, run it in parallel as an additional single-plan critic targeting `c/critique-c.md`).
5. **Cross-review and adaptive debate:**
   - **Round 1 (`full`):** Freeze `a/critique-a.md` (mirror of Template 2) before reading `b/critique-b.md` (launched via fresh `delegate_task`, Template 2; also launch `c/critique-c.md` in parallel if `planner3=` or Round 1 `advisor=` was requested). Evaluate both main approaches and runner-up alternatives.
   - Settle factual disputes via targeted read-only inspection or small probe, never by vote.
   - Build `shared/ledger.md` (short index table + full `## D#` detail sections below) mapping `A-D#` / `B-D#` (and `C-D#` when `planner3=` is active) to canonical `D#` rows. Keep any row resolved against another participant's stated position marked `disputed` until sign-off.
   - **Round 2+ (delta-only, checking `current_round < effective_ceiling` first):** Write `a/round-<N>-a.md` with per-row `Δ since Round <N-1>`, `Incorporated / Rejected (reason)`, and `Overrides position of: <X-D#>`. Launch a fresh `delegate_task` (Template 3) giving mandatory reads (`shared/fact-pack.md`, `shared/ledger.md`, `a/round-<N>-a.md`, own Round 1 critique if any, own prior round files if any, and sibling's latest round file if any) while keeping `plan-*.md` and other Round 1 critiques as on-demand cited references. Support `ACCEPT`, `ACCEPT-WITH-CONDITIONS`, `COUNTER-PROPOSAL`, `BLOCKING-OBJECTION`, and `USER-OPTION` with evidence tags. Prefer a cheap focused confirmation round when below the ceiling; at the ceiling, close every remaining `disputed` row explicitly as `orchestrator-resolved`, `user-option`, or `deadlock`.
6. **User approval gate:** Re-check content-aware workspace drift. Write the full synthesis to `shared/proposed-plan.md` (recording its SHA-256 hash). Keep the Phase 4 chat reply scannable: decisions needed (explicitly noting that approval launches a new top-level execution thread unless the user replies `same_thread=true`), compact ledger table, every blocking row (`user-option`, `deadlock`, `pending-probe`, `orchestrator-resolved`, or any `disputed`) in full, concise viable alternatives, Planning Telemetry, and clickable links to `shared/proposed-plan.md` and `shared/ledger.md`. Require explicit user approval or deferral for every blocking `D#` row before Phase 5.
7. **Handoff to a new execution thread, implement, and verify:** Re-check baseline drift, verify `shared/proposed-plan.md`'s approved SHA-256 hash, promote `shared/proposed-plan.md` + approved decisions directly into `shared/final-plan.md` (recording SHA-256 hashes of `shared/final-plan.md` and `shared/ledger.md`), and create a **new top-level T3 Code thread** via `create_threads` with explicit `interactionMode: "default"` (inheriting the Orchestrator model and current checkout/worktree; if falling back to `t3_thread_launch` from a worktree, pass `workspaceStrategy: {type: "existing_worktree", worktreePath: <current>}`) seeded with **Template 4A**. Reply in the planning thread with the new thread's verbatim `link` and keep the planning thread plan-only. The new execution thread verifies the promoted hashes and baseline, resolves capabilities once (if not already called), launches one fresh `delegate_task(role="implementation")` (Template 4B), pauses for user direction on any deviation stop, confirms single-writer safety on any retry, verifies staged, unstaged, and untracked changes against the latest recorded baseline, runs agreed checks, and reports the end-to-end experiment telemetry summary.
