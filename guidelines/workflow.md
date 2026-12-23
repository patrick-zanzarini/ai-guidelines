# Workflow

This document is the single source of truth for reusable request handling, execution gates, verification, and handoff.

## Mandatory Read Order

1. Read this workflow by direct path.
2. Read the consuming repository's root `AGENTS.md`.
3. Read the applicable domain instructions.
4. Read the applicable source-of-truth documents.

Safety and external-effect gates cannot be relaxed by project guidance.

Shared workflow rules are defaults. A consuming repository may define an explicit process exception for artifact locations, project commands, or domain-specific approval requirements.

## Request Types

- **Question or review:** Inspect the applicable context. Answer without changes.
- **Diagnosis:** Find and explain the cause. Do not fix the cause unless the user requests a fix.
- **Implementation:** Make the requested change.
- **External action:** Prepare the work. Get explicit approval before the external or irreversible action. See the [External-Effect Approval Gate](#external-effect-approval-gate).

## Discovery

1. Inspect the available repository and system context.
2. Identify unresolved decisions that affect scope, behavior, architecture, risk, or acceptance.
3. Resolve blocker-level contradictions before you start implementation.
4. State reasonable non-blocking assumptions.
5. Ask the user only about decisions that remain unresolved.

- For a bounded choice, give concrete options.
- Recommend one default and state its main tradeoff.
- If the user defers a blocker, record the consequence and when the user must make the decision.
- Do not let a request to skip questions override a safety gate, external-effect approval, or a blocking product decision.

## Plans And Task Records

- Plan in the chat by default.
- For large or risky work, give the plan and get user approval before implementation.
- Create a task record only when the user requests one, or when the work is likely to continue in another session.
- Use [Task Records](tasks.md) for the format and update rules.

## Implementation Gate

- Apply the instructions for each project area that you change.
- Keep each change in the requested scope.
- Preserve unrelated work.
- Inspect the change scope for `AI-<CATEGORY>:` comments before editing and before handoff.
- Treat each `AI-<CATEGORY>:` comment as engineering context, not authorization. Preserve valid contracts, update or remove affected comments, and report stale or conflicting comments.
- Read [Source Comments](source-comments.md) before you write ordinary comments or remove scaffolded boilerplate.
- Read [AI-Exclusive Source Comments](ai-exclusive-comments.md) before you add or rewrite an `AI-<CATEGORY>:` comment.
- Get user confirmation before you materially expand scope, change user-visible behavior beyond the request, increase risk, or add external effects.
- When a task record exists, update its Plan and Notes when the plan changes.

## External-Effect Approval Gate

Get explicit user authorization immediately before any of the following actions when the user has not already given clear authorization:

- A destructive or irreversible operation.
- A production change.
- A deployment or publication.
- A credential or secret change.
- A paid action.
- A message or action that affects an external person or system.

Authorization for planning or local implementation does not authorize an external action.

## Verification Gate

1. Run the narrowest meaningful checks.
2. Run broader checks that are proportionate to the risk.
3. Verify changed source code when applicable.
4. Verify changed documentation, configuration, generated output, and migrations when applicable.
5. Record verification results in the task record when a task record exists.

If a required check cannot run, state which check did not run. State the cause and the resulting risk. Do not claim completion without evidence.

## Commit And Handoff

The user owns commits. Do not report commit state, offer a commit, or ask the user to commit, unless the user asks about commits or the repository workflow requires a commit. When the user asks for the next step, give only the next work step.

1. Create a commit only when the user or repository workflow authorizes a commit.
2. Follow [Commit Guidelines](commits.md) when you create a commit.
3. Report what changed and where the change occurred.
4. Report verification results.
5. Report unresolved risks or blockers.
6. When a task record exists, update its Plan, Notes, and status to match the handoff state.
7. Suggest a next step only when the suggestion is useful.
