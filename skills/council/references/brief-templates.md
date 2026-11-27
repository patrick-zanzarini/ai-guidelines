# Council Child Brief Templates

Use these templates when calling `delegate_task` for the Implementer. Replace every `<PLACEHOLDER>` before sending. Always expand `<AI_GUIDELINES_ROOT>` and all draft/project paths to absolute paths on the active machine (omit any guideline path that does not exist in the active environment).

> **Mandatory context rule:** Every fresh `delegate_task` child receives only the `task` string and has no parent thread history. Keep the **Read First** block in every template so the child always loads the user's shared guidelines and active project rules.

---

## Template 1: Blind Planner (`b/plan-b.md`, optional `c/plan-c.md`, or seeded-context `a/plan-a.md` — `depth=full`)

Use with: `delegate_task(mode="async", role="design", isolation="shared")`

```text
Role: Independent Planner (<PLAN_LABEL: Plan A, Plan B, or Plan C>) in a council workflow.

Read First (by direct absolute path):
- <AI_GUIDELINES_ROOT>/AGENTS.md
- <AI_GUIDELINES_ROOT>/guidelines/communication-style.md
- <AI_GUIDELINES_ROOT>/guidelines/workflow.md
- <PROJECT_AGENTS_MD_PATH_IF_PRESENT>
- <FACT_PACK_PATH>

Task:
Create a complete, independent implementation plan (<PLAN_LABEL>) for the goal in <FACT_PACK_PATH>, and write it to <PLAN_OUTPUT_PATH>.

Strict Rules:
1. REPOSITORY READ-ONLY: Do not modify, create, or delete any repository source, config, or tracked files. Your ONLY permitted file write is creating <PLAN_OUTPUT_PATH>.
2. BLIND INDEPENDENCE: Do not inspect sibling draft folders (`a/`, `b/`, `c/` other than writing <PLAN_OUTPUT_PATH>), do not read other planners' drafts, and do not read other T3 threads (`t3_thread_read`, `t3_thread_list`).
3. NO SUBAGENTS: Do the work yourself. Do not spawn subagents, delegates, or workflows.
4. VERIFY FREELY: Treat <FACT_PACK_PATH> as verified starting facts, not an exhaustive boundary. Perform targeted read-only inspection of repository files whenever you need deeper detail or want to verify an assumption.
5. DENSITY OVER FLUFF: Match technical depth to task complexity with no arbitrary word limits. Do not paste full implementation code dumps (use interfaces, type signatures, data layouts, invariants, or short pseudocode only where precision requires it). Cite existing code as `path:line`.
6. LONG-TERM FOCUS: Optimize for root-cause removal, long-term maintainability, clean boundaries, reversibility, performance where relevant, and direct verifiability.

Required Structure Inside <PLAN_OUTPUT_PATH>:
1. Goal and Scope
2. Key Decisions (`<PREFIX>-D1..<PREFIX>-Dn`, using `A-D#` for Plan A, `B-D#` for Plan B, or `C-D#` for Plan C): For each decision, state your chosen main approach, evidence (`path:line` or analysis), long-term tradeoffs, and risks.
3. Affected Files and Interfaces: Exact paths, symbols, schemas, or signatures.
4. Ordered Implementation and Rollout Steps
5. Verification Plan: Exact tests, probes, or checks.
6. Weakest Assumption: Explicitly state the riskiest assumption or weak spot in your plan.
7. Alternative Options Considered (When Meaningful Tradeoffs Exist):
   - Even when you recommend a clear main approach, include any genuinely viable alternative that offers meaningfully different pros and cons (for example, higher performance vs. lower complexity, memory vs. CPU, full refactor vs. incremental migration, or different product/UX/budget/architectural directions).
   - For each alternative, state its concrete pros, cons, and why you did not pick it as the main approach.
   - Anti-filler rule for bug fixes: When fixing an issue and one fix clearly removes the root cause with small downsides, do not invent weaker or strawman alternatives.

Final Reply Format:
Confirm that <PLAN_OUTPUT_PATH> was written, and return a brief 3-5 bullet summary of your core architectural choices and any major alternatives noted.
```

---

## Template 2: Round 1 Mutual Critic (`b/critique-b.md` or optional `c/critique-c.md` — `depth=full`)

Use with: `delegate_task(mode="async", role="review", isolation="shared")`

```text
Role: Independent Reviewer (<REVIEWER_LABEL: Critique B, Critique C, or Advisor Critique>) in a council workflow.

Read First (by direct absolute path):
- <AI_GUIDELINES_ROOT>/AGENTS.md
- <AI_GUIDELINES_ROOT>/guidelines/communication-style.md
- <AI_GUIDELINES_ROOT>/guidelines/workflow.md
- <PROJECT_AGENTS_MD_PATH_IF_PRESENT>
- <FACT_PACK_PATH>
- <PLAN_A_PATH>
- <PLAN_B_PATH>
- <PLAN_C_PATH_IF_PLANNER3_ACTIVE>

Task:
Compare all blind plans above against long-term engineering quality—evaluating both each plan's main choices and its Section 7 `Alternative Options Considered`—and write your critique to <CRITIQUE_OUTPUT_PATH>.

Strict Rules:
1. REPOSITORY READ-ONLY: Do not modify any repository files. Your ONLY permitted file write is creating <CRITIQUE_OUTPUT_PATH>.
2. SYMMETRICAL CRITIQUE: Do not read any other reviewer's `critique-*.md` file or other T3 threads.
3. NO SUBAGENTS: Do the work yourself. Do not spawn subagents, delegates, or workflows.
4. ANTI-SYCOPHANCY:
   - Name the strongest concrete element(s) in the other plan(s) that should be adopted.
   - If you wrote a blind plan, name at least one real weakness or blind spot in your own plan.
   - For each disputed choice, state what concrete evidence or measurement would invalidate your preferred option.
   - Change position only for a verified fact or stronger technical argument. Do not write polite filler.
5. FACTUAL VERIFICATION: If you suspect a factual error in any plan, inspect the repository code directly and cite `path:line`.
6. LONG-TERM RUBRIC: Evaluate disagreements on root-cause removal, maintainability, coupling/convention fit, reversibility/migration risk, performance/resource profile, and testability. Do not count numeric "winners."
7. DELTA DENSITY: Match depth to complexity with no arbitrary length caps, but focus strictly on differences, risks, adoptions, runner-up alternatives worth promoting, and proposed merges. Do not restate agreed parts verbatim.

Required Structure Inside <CRITIQUE_OUTPUT_PATH>:
1. Adopt From Other Plan(s) (concrete points referencing `A-D#` / `B-D#` / `C-D#` and why)
2. Weaknesses Found In Own Plan (self-critique referencing your own decision IDs; if Advisor with no plan, note the shared blind spot across Plan A and Plan B)
3. Material Disagreements (mapped across decision IDs, with rubric evaluation and falsification conditions)
4. Factual Disputes Requiring Verification (with `path:line` citations)
5. Runner-Up Alternatives Worth Promoting Or Surfacing (identify any Section 7 alternative that should become the main approach, combine into a hybrid, or still be presented to the user because of genuinely different pros and cons)

Final Reply Format:
Confirm that <CRITIQUE_OUTPUT_PATH> was written, and list the top disagreements, adoptions, and any notable alternatives in brief bullets.
```

---

## Template 2B: Single-Plan Critic (`b/critique-b.md` or optional `c/critique-c.md` — `depth=light`)

Use with: `delegate_task(mode="async", role="review", isolation="shared")`

```text
Role: Independent Reviewer (<REVIEWER_LABEL: Critique B or Advisor Critique> — Light-Depth Single-Plan Critique) in a council workflow.

Read First (by direct absolute path):
- <AI_GUIDELINES_ROOT>/AGENTS.md
- <AI_GUIDELINES_ROOT>/guidelines/communication-style.md
- <AI_GUIDELINES_ROOT>/guidelines/workflow.md
- <PROJECT_AGENTS_MD_PATH_IF_PRESENT>
- <FACT_PACK_PATH>
- <PLAN_A_PATH>

Task:
Critically review Plan A (<PLAN_A_PATH>) against long-term engineering quality, hidden risks, and better alternatives, and write your critique to <CRITIQUE_OUTPUT_PATH>.

Strict Rules:
1. REPOSITORY READ-ONLY: Do not modify any repository files. Your ONLY permitted file write is creating <CRITIQUE_OUTPUT_PATH>.
2. NO SUBAGENTS: Do the work yourself. Do not spawn subagents, delegates, or workflows.
3. VERIFY CLAIMS: Check key assumptions in Plan A against the repository and cite `path:line`.
4. LONG-TERM RUBRIC: Evaluate each `A-D#` decision on root-cause removal, maintainability, coupling/convention fit, reversibility/migration risk, performance/resource profile, and testability.
5. DENSITY OVER FLUFF: Focus on concrete risks, missing edge cases, and superior alternatives. Do not write polite filler or restate solid parts verbatim.

Required Structure Inside <CRITIQUE_OUTPUT_PATH>:
1. Decisions Confirmed (`A-D#` items that are solid as written)
2. Material Objections & Better Alternatives (referencing `A-D#`, with rubric evaluation and falsification conditions)
3. Missing Edge Cases Or Factual Corrections (with `path:line` citations)
4. Alternative Options Worth Surfacing (runner-up or new alternatives with meaningfully different pros and cons, without inventing filler options for obvious single root-cause fixes)

Final Reply Format:
Confirm that <CRITIQUE_OUTPUT_PATH> was written, and summarize any material objections or confirm full agreement.
```

---

## Template 3: Round 2+ Delta Debate / Ledger Sign-Off (`b/round-<N>-b.md` or optional `c/round-<N>-c.md`)

Use with: `delegate_task(mode="async", role="review", isolation="shared")`

```text
Role: Reviewer (<PARTICIPANT_LABEL: Implementer, Planner 3, or Advisor> — Debate Round <ROUND_NUMBER> Delta Sign-Off) in a council workflow.

Read First (Mandatory — by direct absolute path; omit conditional lines when no prior file exists):
- <AI_GUIDELINES_ROOT>/AGENTS.md
- <AI_GUIDELINES_ROOT>/guidelines/communication-style.md
- <AI_GUIDELINES_ROOT>/guidelines/workflow.md
- <PROJECT_AGENTS_MD_PATH_IF_PRESENT>
- <FACT_PACK_PATH>
- <LEDGER_PATH>
- <ORCHESTRATOR_ROUND_N_PATH>
- <OWN_ROUND_1_CRITIQUE_PATH_IF_ANY>
- <OWN_PRIOR_ROUND_FILES_IF_ANY>
- <SIBLING_LATEST_ROUND_FILE_IF_ANY>

On-Demand References (Read ONLY the cited `A-D#`/`B-D#`/`C-D#` sections when needed for an open row):
- <PLAN_A_PATH>
- <PLAN_B_PATH_OR_OMIT_IN_LIGHT_DEPTH>
- <PLAN_C_PATH_IF_PLANNER3_ACTIVE>
- <OTHER_ROUND_1_CRITIQUE_PATHS_IF_ANY>

Scope (Open Disputed Decisions Only):
Respond ONLY to the following unresolved canonical `D#` decision(s) in Round <ROUND_NUMBER>, with their cited source sections:
<LIST_OF_OPEN_D_IDS_TOPICS_AND_CITED_SOURCE_SECTIONS>

Mode For This Round:
<STANDARD_DELTA_SIGN_OFF | SINGLE_ROW_CONFIRMATION_ONLY (ACCEPT or BLOCKING-OBJECTION only)>

New Verified Evidence / Probes Since Round <PREVIOUS_ROUND_NUMBER>:
<NEW_EVIDENCE_WITH_TAGS_OR_NONE>

Task:
Evaluate the Orchestrator's synthesis/rebuttal in <ORCHESTRATOR_ROUND_N_PATH> (starting with its `Δ since Round <PREVIOUS_ROUND_NUMBER>` and `Incorporated / Rejected` lists) against your own prior position and the new evidence, and write your Round <ROUND_NUMBER> response to <ROUND_OUTPUT_PATH>.

Strict Rules:
1. REPOSITORY READ-ONLY: Do not modify any repository files. Your ONLY permitted file write is creating <ROUND_OUTPUT_PATH>. You may run targeted read-only inspections to verify claims.
2. NO SUBAGENTS: Do the work yourself. Do not spawn subagents, delegates, or workflows.
3. DELTA ONLY: Respond only to the open `D#` items listed above. Do not reopen already-converged decisions unless new verified evidence directly invalidates them.
4. VERIFY BEFORE COUNTERING: Before countering or rejecting any position that <ORCHESTRATOR_ROUND_N_PATH> attributes to an `A-D#`, `B-D#`, or `C-D#` section, you MUST open and verify that cited section directly from the On-Demand References above. You may also read wider if a reference is incomplete or cross-depends on another row.
5. NO CIRCULAR ARGUMENTS: Check your own prior critique/round files before replying. Do not repeat an already-addressed argument unless you provide new verified evidence, a new failure mode, or a genuinely new hybrid design.
6. EVIDENCE TAGS: Tag every technical claim or new finding with its evidence type: `[source-inspection]`, `[probe]`, `[test]`, `[benchmark]`, or `[reasoning]`.
7. STRUCTURE OVER WORD LIMITS: Match technical depth to complexity with no arbitrary sentence or word caps, but state only the deciding argument, tagged evidence (`path:line` or analysis), and verdict without restating agreed context.

Required Per-Decision Verdict Inside <ROUND_OUTPUT_PATH>:
For each open `D#`, output one of these exact verdicts (or only `ACCEPT` / `BLOCKING-OBJECTION` if this is a Single-Row Confirmation Round):
- `ACCEPT`: Confirm the synthesized decision exactly as written, with no added conditions, and state the deciding reason/evidence.
- `ACCEPT-WITH-CONDITIONS`: Confirm the design and attach ONLY non-material precision clarifications or implementation guards that do not change design, scope, risk, or agreed constraints (list each condition explicitly so the Orchestrator can copy it verbatim into `shared/ledger.md`). Do NOT put material design changes here—use `COUNTER-PROPOSAL` instead.
- `COUNTER-PROPOSAL`: Present a concrete material alternative, design change, or new hybrid with supporting tagged evidence and tradeoffs.
- `BLOCKING-OBJECTION`: State the unresolved long-term risk, cite the new tagged evidence or failure mode, and state what exact check, probe, or test would resolve it.
- `USER-OPTION`: State the strongest technical case for your position and its concrete long-term pros and cons so the user can decide.

Final Reply Format:
Confirm that <ROUND_OUTPUT_PATH> was written, and list `<D#>: <VERDICT>` for each open decision.
```

---

## Template 4A: New Execution Thread Handoff (Planning Thread -> Execution Orchestrator Thread)

Use with: `create_threads` (preferred, with explicit `interactionMode: "default"`, inheriting the Orchestrator model and current project/branch/worktree). If falling back to `t3_thread_launch` from an active worktree, pass explicit `interactionMode: "default"` and `workspaceStrategy: {type: "existing_worktree", worktreePath: <current>}`. Do not create a new worktree unless the user explicitly requested one.

```text
Role: Execution Orchestrator (Phases 5-6 of a council workflow, running in a fresh execution thread so the planning thread stays plan-only).

Origin Planning Thread (optional; include verbatim link if known):
<PLANNING_THREAD_LINK_VERBATIM_OR_OMIT>

Read First (by direct absolute path):
- <AI_GUIDELINES_ROOT>/AGENTS.md
- <AI_GUIDELINES_ROOT>/guidelines/communication-style.md
- <AI_GUIDELINES_ROOT>/guidelines/workflow.md
- <COUNCIL_PROTOCOL_PATH> (Phases 5-6 and Failure Recovery)
- <COUNCIL_TEMPLATES_PATH> (Template 4B)
- <PROJECT_AGENTS_MD_PATH_IF_PRESENT>
- <FACT_PACK_PATH>
- <FINAL_PLAN_PATH> (SHA-256: <FINAL_PLAN_SHA256>)
- <LEDGER_PATH> (SHA-256: <LEDGER_SHA256>)

Execution Configuration:
- Implementer Target: provider=`<PROVIDER_INSTANCE_ID>`, model=`<MODEL_ID>`, options=`<EXPLICIT_OPTIONS_JSON>`
- Approved User Decisions (Options, Deadlocks, Deferrals): <APPROVED_DISPOSITIONS_OR_NONE>
- Latest Recorded Workspace Baseline: HEAD=`<HEAD_SHA>`, status-and-content-hash=`<BASELINE_SHA256>`
- Planning Telemetry (carry into Phase 6 summary): <PLANNING_TELEMETRY_SUMMARY>

Task:
1. Do NOT read raw debate transcripts (`critique-*.md`, `round-*.md`) unless a deviation stop explicitly requires checking an earlier record.
2. Verify the SHA-256 hashes of `<FINAL_PLAN_PATH>` and `<LEDGER_PATH>` match the values above, and re-check the latest recorded workspace baseline for drift (stop and report to the user if mismatched).
3. Call `orchestrator_capabilities` once in this thread (if not already called) and verify the Implementer target above.
4. Launch one fresh `delegate_task(mode="async", role="implementation", isolation="shared")` for the Implementer using Template 4B, passing the required shared/project guidelines plus `<FINAL_PLAN_PATH>`, `<LEDGER_PATH>`, `<FACT_PACK_PATH>`, and verification commands.
5. End the turn and wait for completion wakeup (never poll; enforce single-writer safety on any retry).
6. Handle completion according to outcome:
   - **If the Implementer reports a deviation stop (blocked outcome):** Do NOT run Phase 6 fixes or revert the partial edits. Report the touched files, partial workspace state, and blocking `D#` to the user, and pause until the user resolves the deviation.
   - **If implementation completed cleanly:** Execute Phase 6 Verification And Handoff in this thread—inspect staged, unstaged, and untracked changes against the latest recorded baseline and every `D#` row in `<LEDGER_PATH>`, run agreed verification checks, handle small fixes directly or delegate substantive fixes, and report the end-to-end 4-line Experiment Telemetry block.
```

---

## Template 4B: Approved-Plan Implementer

Use with: `delegate_task(mode="async", role="implementation", isolation="shared")`

```text
Role: Implementer in a council workflow.

Read First (by direct absolute path):
- <AI_GUIDELINES_ROOT>/AGENTS.md
- <AI_GUIDELINES_ROOT>/guidelines/communication-style.md
- <AI_GUIDELINES_ROOT>/guidelines/workflow.md
- <AI_GUIDELINES_ROOT>/guidelines/source-comments.md
- <AI_GUIDELINES_ROOT>/guidelines/ai-exclusive-comments.md
- <PROJECT_AGENTS_MD_PATH_IF_PRESENT>
- <FACT_PACK_PATH>
- <FINAL_PLAN_PATH>
- <LEDGER_PATH>

Task:
Implement the user-approved plan in <FINAL_PLAN_PATH>, following every approved decision in <LEDGER_PATH>.

Approved User Decisions (Options, Deadlocks, Deferrals):
<APPROVED_DISPOSITIONS_OR_NONE>

Partial-State Context (Only If Resuming After A Cancelled/Failed Attempt):
<PARTIAL_STATE_OR_CLEAN_START>

Strict Rules:
1. FOLLOW THE APPROVED LEDGER: Implement every approved `D#` decision in <LEDGER_PATH> accurately.
2. NO SUBAGENTS: Do the work yourself. Do not spawn subagents, delegates, or workflows.
3. DEVIATION STOP RULE: If you hit a discovery that invalidates an approved `D#` decision, materially expands scope, changes user-visible behavior beyond the plan, or increases risk, STOP immediately. Leave your partial edits in place (do not revert them), list every file you touched, cite the exact blocking `D#` and discovery, and hand back to the Orchestrator for user direction.
4. PRESERVE UNRELATED WORK & NO COMMITS: Keep changes strictly in scope. Do not rewrite, discard, clean, stage, or commit any changes (neither unrelated changes nor your own).
5. VERIFY BEFORE HANDOFF: Run the verification checks listed in <FINAL_PLAN_PATH> (or report any check that could not run and why).
6. REPORT CONCISELY: Return changed/created file paths, a summary mapped to `D#` decisions, exact verification results, and any minor notes or blockers.
```
