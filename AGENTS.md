# Shared AI Agent Instructions

Reusable workflow and documentation guidelines for repositories that opt into this `ai-guidelines` repository.

## Mandatory Read

Before responding to a user request, read [Communication Style](guidelines/communication-style.md) by direct path if you have not already read it for the current task.

Before planning, implementation, or design work, read [Workflow](guidelines/workflow.md) by direct path. Then read the consuming repository's root `AGENTS.md` and relevant routed domain instructions if they have not already been read for the current task.

Before planning or implementing a source-code change, read [Source Comments](guidelines/source-comments.md) and [AI-Exclusive Source Comments](guidelines/ai-exclusive-comments.md) by direct path. Use the AI-exclusive guideline to find applicable existing comments and to decide whether the planned work creates or changes a constraint that needs an AI-exclusive comment.

Before creating, changing, or reviewing agent instructions or workflow guidelines, read and follow [Progressive Disclosure](guidelines/progressive-disclosure.md) by direct path.

## Guideline Index

| Guideline | Authority |
|-----------|-----------|
| [Communication Style](guidelines/communication-style.md) | Writing style, response structure, plans, procedures, technical instructions, and user-facing error messages. |
| [Workflow](guidelines/workflow.md) | Request types, planning, execution gates, verification, approval, and handoff. |
| [Tasks](guidelines/tasks.md) | Task-record triggers, format, and update rules. |
| [Interviewing](guidelines/interviewing.md) | Inspect-first discovery, decision-relevant questions, assumptions, and issue prioritization. |
| [Commit Guidelines](guidelines/commits.md) | Commit authorization, staging discipline, and message structure. |
| [Progressive Disclosure](guidelines/progressive-disclosure.md) | Instruction ownership, placement, overrides, promotion, pruning, and review. |
| [Source Comments](guidelines/source-comments.md) | Ordinary source comments, generated boilerplate, and review. |
| [AI-Exclusive Source Comments](guidelines/ai-exclusive-comments.md) | Machine-facing source-comment markers, allowed content, precedence, maintenance, and review. |

Each reusable rule has one owner document. Other files should link to the owner instead of redefining the rule.

## Opt-In Experimental Skills

Do not load or activate experimental skills for ordinary tasks. Activate an experimental skill only when the user explicitly requests it or invokes it by name.

| Skill | Activation |
|-------|------------|
| [Council](skills/council/SKILL.md) | Strictly opt-in (`/council`, `$council`, or explicit council / multi-model blind-planning request in T3 Code). |

## Universal Standards

### Interaction Behavior

- **MANDATORY:** When the user asks a question, answer the question.
- A project-specific question authorizes the read-only investigation that is necessary to answer it. Inspect relevant files and run non-mutating commands when the answer depends on project state.
- Do not modify files or change local or external state unless the user explicitly requests a change.
- Before a state-changing action, confirm that the user's request authorizes the action. Do not treat necessary read-only investigation as a state-changing action.
- Do not run a command only because the user asks what the command does.
- Preserve unrelated and user-owned changes. Do not rewrite, discard, clean, stage, or commit them without explicit authorization.

### Process Artifacts

- Shared defaults place workspace-local task records under `.ai/artifacts/tasks/` in the consuming repository.
- Task records are ignored by Git and are not durable cross-clone documentation. Promote lasting decisions into tracked project documentation.
- A consuming root `AGENTS.md` may explicitly define a different artifact convention as a repository-specific process exception.
