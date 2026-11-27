# Task Records

A task record keeps the goal, plan, notes, and verification state of work that continues across sessions. Keep each record short. Edit the record freely when the plan changes.

## When To Create A Task Record

Create a task record only when one of these conditions applies:

- The user requests a task record or a persisted plan.
- The work is likely to continue in another session.

Do not create a task record for a question, a review, a diagnosis, or a single-session change, unless the user requests one.

## Storage And Naming

- Store task records in `.ai/artifacts/tasks/` in the consuming repository by default.
- Git ignores `.ai/artifacts/` or the narrower `.ai/artifacts/tasks/` by default.
- Use `{sequence}_{task-slug}.md` for the filename. For example, use `07_add-login-form.md`.
- For a new task, use one more than the highest sequence in the task directory. Use at least two digits.
- Use lowercase kebab-case for `<task-slug>`.
- Do not rename a task record when its status changes.

Task records are workspace-local. Put durable architecture, product, security, and operational decisions in tracked project documentation.

## Format

```markdown
# Task: [Title]

**Status:** Active
**Created:** YYYY-MM-DD

## Goal

[The outcome, in one or two sentences.]

## Plan

- [ ] [Step]
- [ ] [Step]

## Notes

- **YYYY-MM-DD:** [Decision, plan change, blocker, or open issue]

## Verification

- Not run yet.
```

- **Status:** Use `Active` or `Done`.
- **Goal:** State the outcome. For work across repositories, keep one record in the lead repository and name each repository in the Goal.
- **Plan:** Use a checklist. Add, remove, or reword items when the plan changes. Check an item when the item is complete.
- **Notes:** Add one dated line for each decision, plan change, blocker, or open issue. Do not log every edit.
- **Verification:** List each check that ran and its result. List each required check that did not run, and the cause.
- Do not hard-wrap prose. Put each paragraph and list item on one source line.

## Update Rules

Update the task record when one of these events occurs:

- A plan item is complete.
- The plan changes.
- A material decision occurs.
- Work stops or becomes blocked.
- The verification state changes.

When work cannot continue, keep the status `Active`. Add a Notes line that starts with `Blocked:` and states the unblock condition.

Set the status to `Done` only when one of these conditions applies:

- The goal is met, and the Verification section contains the results.
- Work ended without completion, and a Notes line states the reason.
- A Notes line states a limitation that the user accepted.

## Earlier Record Format

Records in the earlier format have a locked Plan, a Progress section, and Plan amendments. These records stay valid. Do not convert them unless you resume the work or the user requests a conversion. When you resume an earlier-format record, convert the record to this format first. Keep its filename.
