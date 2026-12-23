---
name: plan-review
description: >-
  Lightweight in-thread cross-model plan review for T3 Code. Sends the active
  draft plan to a second model (default: Claude Opus 5.5 at high effort) for
  one read-only engineering critique, then reconciles feedback in the same
  thread. Strictly opt-in: activate ONLY when the user explicitly requests a
  plan review, invokes `/plan-review` or `$plan-review`, or asks to consult
  Opus or another model on a plan. Never activate automatically.
---

# Plan Review (Opt-In Only)

Activate this skill **only** when the user explicitly asks to review a plan with another model (for example, `/plan-review`, `$plan-review`, or asking to consult Opus on a plan). Never activate this skill automatically for ordinary planning or coding tasks.

This skill stays lightweight and in-thread. Do not create council artifact folders, SHA-256 hashes, decision ledgers, or a separate execution thread. If the user wants independent blind multi-model plans or multi-round debate, use [Council](../council/SKILL.md) instead.

## Defaults And Overrides

| Setting | Default | Override Example |
| --- | --- | --- |
| **Author** | Current model running the active T3 Code thread | Switch model in T3 Code before starting |
| **Reviewer** | `Claude Opus 5.5` (`claudeAgent`, `claude-opus-5-5`, `effort: high`). If the Author is already `Claude Opus 5.5`, default to `Gemini 4 Neon` (`antigravity`, `gemini-4-neon`, `thought_level: high`) and state the swap explicitly. | `reviewer=Sol 6.2 high` or `with Sol 6.2 xhigh` |
| **Effort On Override** | Pass `high` explicitly whenever the user names a reviewer without an effort level (never accept provider defaults such as Codex `low` or Claude `medium`). | `reviewer=Sol 6.2 xhigh` |
| **Review Scope** | One read-only critique pass (`isolation: "shared"`), reconciled in the current thread | Re-run with a fresh `delegate_task` only if the user asks for a second pass |

## Invocation Examples

- `/plan-review` (reviews the draft plan already in the thread)
- `/plan-review Redesign the skill execution pipeline`
- `$plan-review`
- `Use plan-review with Sol 6.2 high on this plan`

## Prerequisites

1. Verify that T3 Code orchestration tools (`orchestrator_capabilities` and `delegate_task`) are available. T3 Code tools may load late; try `orchestrator_capabilities` once before reporting them absent.
2. Follow the active repository's `AGENTS.md` and the shared guidelines in `<AI_GUIDELINES_ROOT>/AGENTS.md` when present. Resolve `<AI_GUIDELINES_ROOT>` to its absolute path on the active machine before writing the reviewer brief.

## Procedure

1. Prepare the draft plan.
   - If a concrete draft plan already exists in the current thread, use that draft.
   - If no draft plan exists yet, inspect the relevant repository files read-only and draft a concise, grounded plan first (goal, scope, ordered steps, affected files and symbols, key risks, and open questions).
2. Resolve delegation capabilities.
   - Call `orchestrator_capabilities` once per thread (skip if already called in this thread).
   - Match the Reviewer's `providerInstanceId`, `model`, and explicit effort option name (`effort`, `reasoningEffort`, or `thought_level`).
   - Confirm `canRunChildTask` and, for cross-provider delegation, `canRunCrossProviderChildTask`.
   - If T3 delegation tools or the requested reviewer are unavailable, stop and report the error. Never substitute another model silently and never fall back to native subagents.
3. Launch one read-only critique.
   - Call `delegate_task(mode="async", role="review", isolation="shared")` using the Reviewer Brief Template below.
   - Include the full draft plan, exact relevant file paths, user constraints, and expanded absolute paths to applicable guideline files.
4. Wait for completion wakeup.
   - Inform the user that the review started and include the child thread link verbatim when available.
   - End the turn and wait for T3 Code to wake the thread.
   - Never poll a running child with `task_status`, `sleep`, or `t3_thread_read`.
5. Verify and reconcile the critique.
   - When the reviewer completes, inspect any disputed code claim or `path:line` reference directly in the repository before deciding.
   - Evaluate every pushback on technical merit: adopt verified defect fixes, justified scope cuts, and better ordering; reject weak or ungrounded suggestions with clear technical reasons.
6. Present the reconciled result in the current thread.
   - State the reviewer's verdict and link the reviewer thread verbatim.
   - List the adopted changes and why they improve the plan.
   - List any rejected suggestions with concrete technical reasons.
   - Present the updated plan (or exact changes to the draft plan).
   - List any remaining open decisions that need user input.
7. Wait for user direction.
   - Do not modify repository files, create task records, or start implementation until the user asks.

## Reviewer Brief Template

Replace every `<PLACEHOLDER>` before calling `delegate_task`. Omit any guideline path that does not exist in the active environment.

```text
Role: Independent Plan Reviewer (single-pass read-only critique).

Read First (by direct absolute path):
- <AI_GUIDELINES_ROOT>/AGENTS.md
- <AI_GUIDELINES_ROOT>/guidelines/communication-style.md
- <AI_GUIDELINES_ROOT>/guidelines/workflow.md
- <PROJECT_AGENTS_MD_PATH_IF_PRESENT>

User Goal And Constraints:
<GOAL_AND_CONSTRAINTS>

Key Repository Paths To Verify:
<LIST_OF_RELEVANT_FILE_PATHS>

Draft Plan To Review:
<FULL_DRAFT_PLAN>

Strict Rules:
1. READ-ONLY: Do not modify, create, or delete any files.
2. NO SUBAGENTS: Do the work yourself. Do not spawn subagents, delegates, or workflows.
3. VERIFY CLAIMS: Inspect the relevant repository files directly. Cite exact `path:line` locations for factual corrections, runtime defects, or missed coupling.
4. ANTI-SYCOPHANCY: Skip polite filler and do not restate solid parts of the plan verbatim. Focus on real defects, over-engineering or YAGNI scope cuts, flawed step ordering, missing edge cases, and hidden assumptions.
5. LONG-TERM FOCUS: Evaluate the plan for root-cause removal, maintainability, readability, convention fit, reversibility, and testability.

Required Output Structure:
1. Verdict: One or two sentences (`approve`, `approve with changes`, or `rework`).
2. Real Defects Or Factual Corrections: Concrete issues found in the plan or codebase with `path:line` citations.
3. Scope Cuts Or Over-Engineering To Remove: Parts of the plan that add complexity without clear near-term value.
4. Step Ordering Or Dependency Fixes: Sequencing changes that reduce risk or rework.
5. Better Alternatives Worth Considering: Only genuinely stronger long-term options with concrete pros and cons (omit filler alternatives).
6. Open Decisions For The User: Unresolved product or architecture choices that need user direction (omit if none).
```
