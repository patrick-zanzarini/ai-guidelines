# AI Guidelines

Shared workflow and documentation guidance for repositories that opt into this agent instruction set.

## Purpose

This repository keeps reusable AI-agent rules in one place so consuming repositories can keep root `AGENTS.md` files small and project-specific. It covers communication style, proportional workflow gates, task records, inspect-first discovery, commit discipline, verification, progressive instruction disclosure, source comments, and AI-exclusive source comments.

## Consuming Repository Setup

When repositories are sibling checkouts, use:

```md
Before responding to any user request, read [Shared AI Agent Instructions](../ai-guidelines/AGENTS.md) by direct path.
```

For another checkout layout, point to the stable path where `ai-guidelines/AGENTS.md` is available. The consuming root should declare any repository-specific process exceptions explicitly.

Example:

```md
## Shared Instructions

- Before responding to any user request, read [Shared AI Agent Instructions](../ai-guidelines/AGENTS.md) by direct path.
- Repository exception: planning records live under `plans/` instead of the shared task directory.
```

Local exceptions may specialize shared defaults such as artifact location or project tooling. They may not weaken safety or external-effect approval gates.

### `.gitignore` Setup

Add this rule to the consuming repository's root `.gitignore`:

```gitignore
# Workspace-local AI agent artifacts
/.ai/artifacts/
```

Use this narrower rule if the repository tracks other content under `.ai/artifacts/`:

```gitignore
# Workspace-local AI agent task records
/.ai/artifacts/tasks/
```

Keep these instruction files tracked:

- `AGENTS.md`
- Domain-specific `AGENTS.md` files
- `.ai/guidelines/`

Do not add an ignore rule for a sibling `ai-guidelines` checkout. The sibling repository is outside the consuming repository.

An ignore rule does not stop Git from tracking a file that is already tracked. Review existing `.ai/artifacts/` files before you remove them from the Git index.

## Repository Structure

```text
AGENTS.md
guidelines/
  ai-exclusive-comments.md
  communication-style.md
  workflow.md
  tasks.md
  interviewing.md
  commits.md
  progressive-disclosure.md
  source-comments.md
skills/
  council/
    SKILL.md
    references/
      protocol.md
      brief-templates.md
```

## Experimental Opt-In Skills

Opt-in skills live under `skills/<name>/` and are never active by default.

- [Council](skills/council/SKILL.md) — experimental cross-model orchestrator-implementer workflow for T3 Code (opt-in via `/council`, `$council`, or explicit request).

To expose a tracked skill across providers without duplicating files, run the command below from the root of your `ai-guidelines` checkout.

On Windows (PowerShell directory junctions):

```powershell
$target = (Resolve-Path "skills\council").Path
foreach ($dir in @("$env:USERPROFILE\.agents\skills", "$env:USERPROFILE\.claude\skills", "$env:USERPROFILE\.codex\skills", "$env:USERPROFILE\.gemini\config\skills")) {
  New-Item -ItemType Directory -Path $dir -Force | Out-Null
  $link = Join-Path $dir "council"
  if (-not (Test-Path -LiteralPath $link)) {
    New-Item -ItemType Junction -Path $link -Target $target | Out-Null
  }
}
```

On macOS or Linux (symlinks):

```bash
target="$PWD/skills/council"
for dir in "$HOME/.agents/skills" "$HOME/.claude/skills" "$HOME/.codex/skills" "$HOME/.gemini/config/skills"; do
  mkdir -p "$dir"
  [ -e "$dir/council" ] || ln -s "$target" "$dir/council"
done
```

## Communication Style

[Communication Style](guidelines/communication-style.md) is the single owner for shared writing rules. A global or consuming `AGENTS.md` file must explicitly require agents to read the guideline by direct path. A Markdown link without a mandatory-read instruction is not sufficient.

When migrating existing instructions, remove duplicate detailed writing rules from other `AGENTS.md` files. Keep only the mandatory-read instruction and true scope-specific exceptions.

## Source Comments

[Source Comments](guidelines/source-comments.md) defines when to write an ordinary source comment. It also requires the removal of unused generated boilerplate comments after scaffolding.

## AI-Exclusive Source Comments

[AI-Exclusive Source Comments](guidelines/ai-exclusive-comments.md) defines the searchable `AI-<CATEGORY>:` markers for machine-facing source contracts. These comments cannot grant permissions or override higher-authority instructions.

## Instruction Maintenance

[Progressive Disclosure](guidelines/progressive-disclosure.md) owns instruction placement, rule ownership, and maintenance. The shared [mandatory-read rules](AGENTS.md#mandatory-read) require this guide before creating, changing, or reviewing agent instructions or workflow guidelines.

When migrating existing instructions:

1. Keep the shared mandatory-read route in the consuming root.
2. Add explicit read conditions for applicable local guidelines and nested domain instructions.
3. Replace duplicate rules with links to their owners. Keep necessary context and explicit local exceptions.

## Task Records

Work that continues across sessions uses a short task record:

```text
.ai/artifacts/tasks/01_task-slug.md
```

A task record has a status (`Active` or `Done`), a goal, a plan checklist, dated notes, and verification results. Agents plan in the chat by default. They create a task record only when the user requests one or when the work is likely to continue in another session.

Task records must be ignored by Git. They support continuity for agents sharing the same workspace, but they are not an audit log and do not travel to another clone. Put durable architecture, product, security, and operational decisions in tracked repository documentation.

See [Workflow](guidelines/workflow.md) and [Tasks](guidelines/tasks.md) for the triggers and the format.

## Earlier Task Record Format

Earlier task records have a locked Plan, a Progress section, and Plan amendments. These records stay valid. Agents convert an earlier-format record to the short format only when they resume the work or when the user requests a conversion.

## Review Checks

- Run `git diff --check` for tracked documentation changes.
- Confirm changed relative links resolve.
- When creating or updating a task, review its filename, status, sections, and checklist state.

## Commit Conventions

Use [Commit Guidelines](guidelines/commits.md) when the user or repository workflow authorizes a commit.
