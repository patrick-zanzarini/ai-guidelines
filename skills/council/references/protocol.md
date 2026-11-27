# Council Orchestrator-Implementer Protocol (Experimental, Opt-In)

This document is the single owner for the experimental council workflow in T3 Code. This workflow is strictly opt-in and does not replace default single-model planning. Activate it only when the user explicitly requests the council workflow, blind multi-model planning, or invokes `/council` or `$council`.

## Core Concepts

- **Orchestrator:** The model running the main T3 Code thread. The Orchestrator owns discovery, relay coordination, factual verification, synthesis, baseline diff review, and user communication.
- **Implementer:** The delegated model invoked through T3 Code `delegate_task`. The Implementer creates an independent plan (or single-plan critique in `light` depth), debates long-term tradeoffs, and executes the approved plan.
- **Fact Pack (`shared/fact-pack.md`):** A neutral, fact-only context file produced once by the Orchestrator so both models share verified repository facts without duplicating full-repo discovery.
- **Plan A / Plan B (`a/plan-a.md`, `b/plan-b.md`):** Independent plans produced by the Orchestrator (`A-D#` IDs) and Implementer (`B-D#` IDs) before either model reads the other's plan.
- **Optional 3rd Model (`c/` — zero overhead unless requested):**
  - **`advisor=<model>`:** Joins only as an independent reviewer or tie-breaker (`c/critique-c.md` in Round 1 and/or `c/round-<N>-c.md` on disputed or deadlocked `D#` rows) without writing a full blind third plan.
  - **`planner3=<model>`:** Participates in full 3-way blind planning (`c/plan-c.md` using `C-D#` IDs), Round 1 cross-review (`c/critique-c.md`), and Round 2+ delta debate (`c/round-<N>-c.md`).
- **Decision Ledger (`shared/ledger.md`):** A compact numbered index assigning canonical `D1..Dn` IDs across all plans, tracking sources, positions, status, decisions, and recorded dissent.

---

## Prerequisites And T3 Harness Rules

1. Run triage (Phase 0) **before** resolving delegation capabilities so `depth=skip` never blocks on provider checks.
2. **T3 tool availability:** T3 Code tools can load late (and Claude may need to load them through tool search). Try `orchestrator_capabilities` once before declaring it absent. If `orchestrator_capabilities` or `delegate_task` is unavailable (for example, outside T3 Code), stop and report the limitation. Never silently fall back to single-model planning without user consent.
3. **Always use `delegate_task`:** The Implementer role is a user-requested delegation setting. Use T3 Code `delegate_task` even when the Orchestrator and Implementer share the same provider. Do not use native subagents or Antigravity `run_workflow` for this protocol.
4. **Resolve capabilities once per thread:** Call `orchestrator_capabilities` once before the first `delegate_task`. Verify `providerInstanceId`, `model`, `canRunChildTask`, `canRunCrossProviderChildTask` (when cross-provider), and the provider's effort option name (`effort`, `reasoningEffort`, or `thought_level`).
5. **Default Implementer and effort:**
   - Default Implementer is `Claude Opus 5.5` (`claudeAgent`, `claude-opus-5-5`, `effort: high`).
   - If the Orchestrator is already `Claude Opus 5.5`, automatically default Implementer to `Gemini 4 Neon` (`antigravity`, `gemini-4-neon`, `thought_level: high`) and inform the user explicitly.
   - Always pass `target.options` explicitly. When the user names any delegated model (`Implementer`, `advisor=`, or `planner3=`) without an effort level (for example, `Sol 6.2`), set the provider's effort option to `high` instead of accepting the catalog default (Codex defaults to `low`; Claude defaults to `medium`).
   - Resolve `advisor=` or `planner3=` from the same single `orchestrator_capabilities` call. If any requested provider, model, or option is unavailable, stop and report the error. Never substitute silently.
   - If two participating roles resolve to the same model, warn that diversity will be limited and offer to swap providers or use `depth=light`.
6. **No polling & partial parallel wakeups:**
   - After launching async `delegate_task` calls, end the turn and wait for T3 Code's completion wakeup. Never poll with `task_status`, `sleep`, or `t3_thread_read` on a running child.
   - When one of multiple parallel delegates finishes while a sibling is still running:
     - **Routine success:** Check the child's brief confirmation reply only to confirm success and output path, send a 1-line acknowledgment, and end the turn immediately **without reading or summarizing the finished draft file**. Read all sibling artifacts together once in one batch after all expected delegates complete (keeping freeze checks before cross-review).
     - **Immediate-action exception:** If the finished child **failed, timed out, asked a question, or reported a missing output**, handle it immediately so any retry or answer runs in parallel with the still-running sibling.
7. **Inherited T3 Plan mode:** If the parent thread is in T3 `plan` interaction mode, child tasks inherit it. Planning and review delegates (Phases 2–3) can run cleanly under `plan` or `default` mode; before Phase 5 implementation, ensure the thread or child `interactionMode` permits edits (`default`), or notify the user if the parent mode restricts writes.
8. **No nested subagents in children:** Instruct every child not to spawn subagents or workflows unless explicitly requested (especially when an Antigravity Orchestrator model is used as Implementer).
9. **Path portability:** Templates use `<AI_GUIDELINES_ROOT>` as a placeholder for the shared guidelines checkout. Resolve `<AI_GUIDELINES_ROOT>` to its absolute path on the active machine (from the consuming repository's `AGENTS.md` reference, the real path of this skill's parent repository, or the user's global instruction file) before sending child briefs, and omit any guideline lines that do not exist in the active environment.

---

## Draft Artifact Storage And Isolation

Create one unique run directory per invocation using `<YYYY-MM-DD>_<slug>_<short-id>` (where `<short-id>` is a 4–6 character unique suffix preventing same-day or concurrent collisions):

- **Inside a Git repository:** `<repo-root>/.ai/artifacts/council/<YYYY-MM-DD>_<slug>_<short-id>/`
  - Before writing inside a repository, confirm `.ai/artifacts/` is Git-ignored (`git check-ignore`).
  - If `.ai/artifacts/` is **not** Git-ignored, do **not** create drafts inside the repository (untracked drafts break workspace drift checks). Use a shared-readable directory **outside** the repository—for example, a sibling folder next to the repo root such as `<repo-parent>/.council-drafts/<YYYY-MM-DD>_<slug>_<short-id>/`.
- **Outside a Git repository:** Use a **shared-readable** workspace directory (such as `<active-workspace>/.council/<YYYY-MM-DD>_<slug>_<short-id>/`), never a provider-private temp folder that another provider's child cannot read.

Split drafts into isolated subdirectories so no blind planner sees another planner's folder:

```text
<DRAFT_DIR>/
├── shared/
│   ├── fact-pack.md
│   ├── ledger.md
│   ├── proposed-plan.md    # Written at Phase 4 with SHA-256 hash
│   └── final-plan.md       # Promoted from proposed-plan.md + user choices on approval
├── a/
│   ├── plan-a.md
│   ├── critique-a.md
│   └── round-<N>-a.md
├── b/
│   ├── plan-b.md
│   ├── critique-b.md
│   └── round-<N>-b.md
└── c/                      # Created only when advisor= or planner3= is requested
    ├── plan-c.md           # planner3= only
    ├── critique-c.md
    └── round-<N>-c.md
```

**Child draft-writing rule (token and truncation protection):**
- Planning and review children remain strictly **READ-ONLY** on all repository files.
- As the **sole write exception**, each planning or review child writes its full structured output directly to its single designated file under `<DRAFT_DIR>/b/` (for the Implementer), `<DRAFT_DIR>/c/` (for `advisor=` / `planner3=`), or `<DRAFT_DIR>/a/` (only when the seeded-context guard delegates Plan A to a fresh planner) and returns a brief confirmation summary (file path + 3–5 bullet highlights) to the Orchestrator.
- This prevents the Orchestrator from burning double output tokens copying full drafts and avoids completion-summary truncation on ambitious plans.

**Retention:** Files under `.ai/artifacts/council/` are temporary workspace artifacts. Promote lasting architectural, product, security, or operational decisions into tracked repository documentation per `<AI_GUIDELINES_ROOT>/AGENTS.md`.

---

## Structural Density Rules (No Arbitrary Length Limits)

Do not impose fixed word-count or sentence-count caps on plans, critiques, or rationales. Control token usage through signal density:

1. **Match detail to complexity:** Keep simple decisions brief. Give complex subsystems, performance optimizations, or multi-module architectures full technical depth (invariants, data layouts, state transitions, failure modes, and migration steps).
2. **No full source-code dumps in plans:** Include interfaces, type signatures, schemas, invariants, and short pseudocode only when an algorithm requires precision.
3. **Cite by location:** Reference existing code by `path:line` and symbol name instead of pasting large existing files into drafts.
4. **Delta-only follow-up output:** In critiques and Round 2+ responses, output only adopted points, concrete objections, new verified evidence, and unresolved `D#` decisions. Do not restate the task prompt, copy agreed decisions verbatim, or add polite filler.
5. **Compact Decision Ledger index + `## D#` detail sections:** Keep each table cell in `shared/ledger.md` to a concise summary line (keep the `Decision` cell to 1–2 short summary sentences so the table stays scannable in chat and Round 2+ reads). Place full per-decision specifications, copied `ACCEPT-WITH-CONDITIONS` clauses, and dissent/override details under `## D#` headings below the table.
6. **Clean implementation handoff:** Pass only `shared/final-plan.md`, `shared/ledger.md`, and `shared/fact-pack.md` to the Implementer. Never pass raw debate transcripts.

---

## Phase 0: Triage (`depth=full|light|skip`)

Because this skill is strictly opt-in, an explicit invocation defaults to `depth=full` unless the user specifies `depth=light` / `depth=skip` or accepts a triage recommendation:

- **`full` (default on opt-in):** Blind multi-model planning + structured cross-review debate. Best for architecture changes, multi-module features, performance/memory optimizations, hard-to-reverse changes, and complex tradeoffs.
- **`light` (single plan + cross-model critique):** Orchestrator writes `a/plan-a.md`; Implementer runs a single-plan critique (Template 2B) into `b/critique-b.md`; both resolve any disputed decisions through `shared/ledger.md` and the adaptive Round 2+ gate before Phase 4 Approval.
- **`skip` (exit skill):** Exit `council` immediately and execute the standard single-model workflow. Do not call `orchestrator_capabilities` or create a draft folder.

If the user explicitly invokes `council` on a clearly trivial task (such as a typo or single-line mechanical fix) without setting `depth=full`, briefly recommend `light` or `skip` and ask whether to proceed with `full`.

---

## Phase 1: Shared Neutral Discovery (`shared/fact-pack.md`)

1. Inspect relevant repository files, configuration, tests, and workspace state once (read-only).
2. Capture a **content-aware workspace baseline** (when inside a Git repo):
   - Exact `git rev-parse HEAD` commit.
   - Snapshot of `git status --porcelain` (listing pre-existing staged, unstaged, and untracked paths).
   - Content hash (SHA-256) covering `git diff HEAD` plus the contents of any pre-existing untracked files, so later edits to an already-dirty file are caught by drift checks and Phase 6 separates task changes from pre-existing user work.
3. Write `shared/fact-pack.md` containing only verified facts:
   - User goal and exact requirements.
   - Acceptance criteria and hard constraints (platform, performance budgets, compatibility).
   - Repository root, `HEAD` revision, and content-aware baseline summary/hashes.
   - Relevant file paths, key symbol locations (`path:line`), and short essential excerpts.
   - Open factual unknowns and unresolved product questions.
4. **Fact-only hygiene check:** Before Phase 2, verify that `shared/fact-pack.md` contains **zero** proposed architectures, preferred libraries, or implicit design framing. Remove any solution bias.
5. **Blocker product-question gate:** If blocker-level product ambiguities remain unresolved (per `<AI_GUIDELINES_ROOT>/guidelines/workflow.md` Discovery step 3), ask the user now and append the answers to `shared/fact-pack.md` **before** launching Phase 2 so models do not branch on incompatible assumptions.
6. **High-stakes discovery option:** If file selection itself could bias a major architectural choice, tell the Implementer explicitly that the file list is only a starting point and encourage independent read-only repository inspection.

---

## Phase 2: Planning

### Path A: `depth=full` (Blind Multi-Model Planning)

1. **Seeded-context guard:** If earlier turns in this thread already proposed or debated a specific architecture, the Orchestrator is no longer blind. Either:
   - Spawn a fresh planner delegate using the Orchestrator's own model and `high` effort (Template 1 with `PLAN_LABEL=Plan A`, `A-D#` IDs, writing `a/plan-a.md`) in parallel with `b/plan-b.md` (and `c/plan-c.md` if `planner3=` is active). Record SHA-256 hashes of all delegated plans upon completion **before** opening them for Round 1 critique, or
   - Ask the user to approve a non-blind run explicitly (disclosure alone does not restore independence).
2. **Freeze-before-read invariant:** When the Orchestrator drafts Plan A directly, write and freeze `a/plan-a.md` (recording its SHA-256 hash in the thread) **before** launching `delegate_task` for Plan B (and Plan C if `planner3=` is active)—or in the same parallel tool turn **before** ending the turn so delegated plans cannot exist yet when Plan A is written. Never pass `<DRAFT_DIR>/a/`, `<DRAFT_DIR>/b/`, or `<DRAFT_DIR>/c/` across blind planners.
3. **Launch Plan B (and optional Plan C):** Call `delegate_task(mode="async", role="design", isolation="shared")` using Template 1, passing `shared/fact-pack.md` and output target `b/plan-b.md` (`B-D#` IDs). If `planner3=` is set, launch a second parallel `delegate_task` using Template 1 with output target `c/plan-c.md` (`C-D#` IDs). End the turn and wait for all active planners to wake the thread.
4. **Mid-planning child questions:** If a child pauses with a question, answer factual questions with verified facts only (appending them to `shared/fact-pack.md`) and escalate product questions to the user. Never leak any planner's design into an answer.
5. **Early-exposure recovery:** If any plan is exposed before all blind plans are frozen, discard the compromised draft and regenerate it in a fresh context (or get explicit user approval to continue non-blind).
6. **Freeze delegated plans:** Once all delegated plans (`b/plan-b.md`, plus `a/plan-a.md` or `c/plan-c.md` if delegated) are written, record their SHA-256 hashes before starting Round 1 critique. Do not retroactively edit any frozen blind plan.

### Path B: `depth=light` (Single Plan + Cross-Model Critique)

1. Orchestrator writes `a/plan-a.md` using the Required Plan Structure below (`A-D#` IDs).
2. Orchestrator launches a fresh `delegate_task(mode="async", role="review", isolation="shared")` using Template 2B (Light-Mode Single-Plan Critique), passing `shared/fact-pack.md` and `a/plan-a.md`, with output target `b/critique-b.md`.
   - If `advisor=` is set—or if `planner3=` is set under `depth=light` (inform the user that `planner3=` acts as an additional critic in `light` depth since only one plan is written, unless they prefer `depth=full`)—launch a parallel Template 2B delegate targeting `c/critique-c.md`.
3. When critique finishes, settle any factual disputes with read-only checks, build `shared/ledger.md`, and enter the Adaptive Round Gate (Rounds 2+) if any row remains `disputed`; otherwise go directly to Phase 4.

### Required Plan Structure (`a/plan-a.md`, `b/plan-b.md`, and optional `c/plan-c.md`)

All blind plans must follow the exact same 7-section structure so they align cleanly during review:

1. **Goal and Scope**
2. **Key Decisions (`A-D1..A-Dn` in Plan A; `B-D1..B-Dn` in Plan B; `C-D1..C-Dn` in Plan C):** For each decision, state the chosen main approach, supporting evidence (`path:line` or analysis), long-term tradeoffs, and risks.
3. **Affected Files and Interfaces:** Exact paths, symbols, data layouts, schemas, or signatures (no full code dumps).
4. **Ordered Implementation and Rollout Steps**
5. **Verification Plan:** Exact tests, probes, or checks.
6. **Weakest Assumption:** Explicitly state the riskiest assumption or weak spot in this plan.
7. **Alternative Options Considered (When Meaningful Tradeoffs Exist):**
   - For any key decision where a genuinely viable non-main alternative offers meaningfully different pros and cons (for example, performance vs. maintainability, memory vs. CPU, full refactor vs. incremental migration, or different product/UX/budget/architectural directions), list that alternative alongside its concrete **pros, cons, and why it was not chosen as the main approach**.
   - **Anti-filler rule for bug fixes:** When fixing an issue and one fix clearly removes the root cause with small downsides, do not invent weaker or strawman alternatives.

---

## Phase 3: Cross-Review And Long-Term Debate

### Long-Term Engineering Rubric

Evaluate every disputed decision against these criteria (never use numeric winner-counting):

1. **Root-cause removal:** Eliminates the underlying problem rather than patching symptoms.
2. **Long-term maintainability:** Clarity, ownership boundaries, and ease of safe future change.
3. **Coupling and architecture fit:** Respects module boundaries and repository conventions.
4. **Reversibility and migration risk:** Cost to evolve, roll back, or migrate data/state later.
5. **Performance and resource profile:** Complexity, allocations, memory layout, and hot-path impact when relevant.
6. **Testability and verification surface:** How directly correctness and regressions can be verified.

### Anti-Sycophancy Rules

Both models must obey these rules in every critique and debate round:

- Identify the strongest concrete element in the other plan to adopt.
- Identify at least one real weakness or blind spot in your own plan.
- For each disputed choice, state what concrete evidence or measurement would invalidate your preferred option.
- Change position only for a verified fact or stronger technical argument, never for social agreement.
- Do not write empty praise (such as "both plans are strong").
- Evaluate each `D#` decision independently; do not count which plan "wins."

### Round 1: Symmetrical Mutual Critique (`depth=full`)

1. **Freeze-before-read invariant:** Write and freeze `a/critique-a.md` (recording its SHA-256 hash) **before** launching Template 2—or in the same parallel tool turn before ending the turn—so Critique A is locked before delegated critiques can be read.
2. **Required mirror structure for `a/critique-a.md`:** Use the exact 5 sections from Template 2 in mirror form (`Adopt From Other Plan(s)`, `Weaknesses Found In Plan A`, `Material Disagreements`, `Factual Disputes Requiring Verification`, `Runner-Up Alternatives Worth Promoting Or Surfacing`). Explicitly review both the other plan's main choices and its Section 7 `Alternative Options Considered`.
3. **Launch Critique B (and optional Critique C):** Call a fresh `delegate_task(mode="async", role="review", isolation="shared")` using Template 2, passing `shared/fact-pack.md`, `a/plan-a.md`, `b/plan-b.md` (and `c/plan-c.md` if `planner3=` is active), with output target `b/critique-b.md`. Never pass `a/critique-a.md`.
   - If `planner3=` is active (or `advisor=` is set to join Round 1), launch a parallel `delegate_task` using Template 2 targeting `c/critique-c.md` (with no visibility into `a/critique-a.md` or `b/critique-b.md`).
   - End the turn and wait for all active reviewers to finish.
4. **Settle factual disputes with evidence:** If the models disagree on a verifiable fact (such as allocation behavior, locking, or compatibility), run a targeted read-only inspection or small non-mutating probe immediately. Never resolve a factual dispute by vote.
5. **Build `shared/ledger.md`:** Assign canonical `D1..Dn` IDs across all decisions from all plans:
   - Standard 2-model columns: `| ID | Topic | Sources | Plan A | Plan B | Status | Decision |`
   - When `planner3=` is active, add a `Plan C` column: `| ID | Topic | Sources | Plan A | Plan B | Plan C | Status | Decision |`
   - Put `A-D#` / `B-D#` (and `C-D#`) references in `Sources` (use `—` when a plan did not cover a topic).
   - Allowed `Status` values: `agreed`, `adopted-A`, `adopted-B`, `adopted-C`, `merged`, `disputed`, `pending-probe`, `orchestrator-resolved`, `user-option`, `deadlock`.
   - **Dissent preservation rule:** Mark a row non-disputed (`agreed`, `adopted-*`, `merged`) **only** if all active planners agreed or explicitly accepted that exact resolution after point-by-point comparison. Never describe two proposals as "identical" or "unanimous" unless every clause was compared point by point. Any row resolved against an active participant's stated position MUST stay `disputed` until sign-off (or be explicitly marked `orchestrator-resolved` if closed at the ceiling).
   - Record Round 1's count of `disputed` rows as the stagnation baseline for Round 2.
6. **Early exit:** If zero rows are `disputed` (and none are `pending-probe`) after Round 1, skip Round 2 and proceed to Phase 4.

### Adaptive Round Gate (Rounds 2 To `effective_ceiling`)

1. **Definitions:**
   - **Round numbering:** Round 1 is the initial mutual critique (or light-mode single-plan critique). Round 2 is the first delta sign-off round.
   - **Default soft cap = `2`.**
   - **Default hard ceiling = `4`.**
   - **`max_rounds=N` override:** Sets `effective_ceiling = N` (counting Round 1). Early exit and stagnation stops still apply; `max_rounds=N` raises or lowers the ceiling and never forces unnecessary rounds.
   - **Ceiling check:** Before launching any round `R`, verify `R <= effective_ceiling`. If `max_rounds=1`, do not launch Round 2; mark remaining `disputed` rows as `user-option`, `deadlock`, or `orchestrator-resolved` (preserving every participant's full position) and proceed to Phase 4.
2. **Launching Round `R` (`R >= 2`):**
   - Write `a/round-<R>-a.md` containing, for each open `D#` row:
     1. **`Δ since Round <R-1>`:** Short bulleted change list so reviewers can check what changed without diffing full prose.
     2. **`Incorporated / Rejected (reason)`:** Explicit point-by-point accounting of every condition, objection, or suggestion raised by each participant in Round `R - 1` (prevents lost updates).
     3. **`Overrides position of:`** List any participant decision ID (`B-D#`, `C-D#`) overridden by the synthesis (or `None`). Do **not** write a self-verdict such as `"Orchestrator Verdict: ACCEPT"` on your own synthesis.
     4. **Full proposed text + new verified evidence** (tagged by evidence type: `[source-inspection | probe | test | benchmark | reasoning]`) and exact cited `A-D#`/`B-D#`/`C-D#` section references.
   - Launch a fresh `delegate_task(mode="async", role="review", isolation="shared")` for the Implementer using Template 3, targeting `b/round-<R>-b.md`.
   - If `planner3=` is active—or if `advisor=` is active and open `disputed` rows remain (or when invoking `advisor=` once as a tie-breaker on a frozen `deadlock` row)—launch a parallel fresh `delegate_task` using Template 3 targeting `c/round-<R>-c.md`.
   - **On-demand reference split (input token control):**
     - **Mandatory reads (conditional on existing artifacts):** `shared/fact-pack.md`, `shared/ledger.md`, `a/round-<R>-a.md`, the participant's **own Round 1 critique if one exists** (`critique-b.md`/`critique-c.md`; omitted for a late-joining Round 2+ `advisor=`), the participant's own prior `round-<k>-*.md` files if any, and—in 3-way runs starting at Round 3—the **sibling's latest round file if one exists** (`b/round-<R-1>-b.md` or `c/round-<R-1>-c.md`; in Round 2, no prior sibling round file exists yet, so rely on `a/round-2-a.md` + cited Round 1 critiques).
     - **On-demand references:** `plan-a/b/c.md` and other participants' Round 1 critiques. Instruct the child to read only the specific cited `A-D#`/`B-D#`/`C-D#` sections when needed—with the mandatory guardrail that **before countering or rejecting any position attributed to `X-D#`, the child must open and verify that cited section directly** (and may read wider if a reference is incomplete or cross-depends on another row).
3. **Verdict-to-Status mapping & Verdict Binding (Template 3):**
   - Require every technical claim in Template 3 to carry an evidence tag: `[source-inspection | probe | test | benchmark | reasoning]`.
   - `ACCEPT` -> `agreed`, `adopted-A`, `adopted-B`, `adopted-C`, or `merged` (bound to the exact reviewed text with no added conditions).
   - `ACCEPT-WITH-CONDITIONS` -> maps to the same non-disputed `Status` as `ACCEPT` (`agreed`, `adopted-A`, `adopted-B`, `adopted-C`, or `merged`) for non-material precision clarifications or implementation guards that do **not** change design, scope, risk, or agreed constraints. Copy each condition verbatim into the `## D#` detail section of `shared/ledger.md`. If the Orchestrator judges that any condition materially changes design, scope, risk, or an agreed constraint, treat it as `COUNTER-PROPOSAL` and apply the round gate to **that delta alone**, carrying forward sign-off on unchanged clauses.
   - `COUNTER-PROPOSAL` -> stays `disputed` (counts as progress: new candidate design).
   - `BLOCKING-OBJECTION` -> stays `disputed` if accompanied by new verified evidence (`source-inspection`, `probe`, `test`, or `benchmark`—never pure `reasoning`) or a concrete probe request (`pending-probe`), or moves to `deadlock` if stagnant / ceiling reached.
   - `USER-OPTION` -> `user-option`.
4. **Closing Unresolved Rows At Round End (Confirmation Round vs. Ceiling Closure):**
   - If Round `R` ends with any remaining `disputed` row(s) whose final text or material `COUNTER-PROPOSAL` was not signed off by every active participant:
     - **When `R < effective_ceiling`:** Prefer a cheap **focused confirmation round** (Round `R + 1`) sending only the affected `D#` row(s) and the sibling's counter-proposal to the non-signing participant(s), allowing only `ACCEPT` or `BLOCKING-OBJECTION`.
     - **When `R == effective_ceiling` (or when closing a strictly narrower refinement without another round):** Transition **every** remaining `disputed` row explicitly—never leave a row silently `merged` / "unanimous" without point-by-point sign-off. Mark each closed-without-full-sign-off row **`orchestrator-resolved`** (recording the exact change, who reviewed it, who did not sign off on the final text, and why it was closed in `## D#`), or mark it **`user-option`** / **`deadlock`** as appropriate, and surface every one as blocking in Phase 4.
5. **Per-decision progress and stagnation rules:**
   - Evaluate progress **per open `D#` row** against Round `R - 1`:
     - A `D#` row **progressed** if Round `R` resolved it, produced new verified evidence (`[source-inspection | probe | test | benchmark]`) that changed an assumption, or introduced a genuinely new candidate/hybrid design not yet stress-tested. Pure `[reasoning]` without new facts or a new candidate design does not count as progress.
     - A `D#` row **stagnated** if it produced none of those or repeated an already-addressed argument. Freeze a stagnant row immediately as `deadlock` or `user-option` so it does not consume future rounds, without blocking active progress on other `D#` rows. (Exception: an explicitly requested `advisor=` tie-breaker may review a frozen `deadlock` row once; if still unresolved, keep it `deadlock` for Phase 4.)
   - **Soft cap (Round 2):** After Round 2, stop for standard tasks if no open `disputed` rows remain or if remaining rows are user-owned preferences.
   - **Progress-gated extension (Rounds 3 to `effective_ceiling`):** Automatically run Round `R + 1` **only if** `R < effective_ceiling`, at least one `disputed` row remains, **and** at least one progress condition held in Round `R` (new verified evidence, a new untested hybrid/candidate design, or strictly fewer unresolved `disputed` rows than Round `R - 1`).
   - **Global stagnation stop:** If zero open `D#` rows progressed in Round `R`, stop immediately and escalate remaining open rows to Phase 4.

---

## Phase 4: User Approval Gate

1. **Workspace drift check:** Re-check the content-aware baseline (`HEAD`, `git status --porcelain`, and diff/untracked content hash) against `shared/fact-pack.md`. If relevant repository state changed during planning, refresh `shared/fact-pack.md` with the new baseline and re-evaluate affected `D#` rows before asking for approval.
2. **Write `shared/proposed-plan.md` (Versioned Proposal Artifact):**
   - Write the full detailed synthesis (goal, scope, ordered steps, affected files/interfaces, verification plan, risks, and per-decision details) to `shared/proposed-plan.md` and compute its **SHA-256 hash**.
3. **Present a scannable decision package in chat (do not dump full prose into chat):**
   - **Decisions Needed & Approval Anchor:** List the exact choices required, cite `shared/proposed-plan.md` with its **SHA-256 hash** (so user approval binds to a known revision) plus a clickable link to `shared/ledger.md`, and explicitly state: *"Approval launches a new top-level execution thread for implementation and verification (reply `same_thread=true` to implement in this thread instead)."*
   - **Compact Decision Ledger Index:** Show the compact summary table from `shared/ledger.md` (full specifications and copied conditions remain in the `## D#` sections of `shared/ledger.md` and `shared/proposed-plan.md`).
   - **All Blocking Rows In Full:** Display every `user-option`, `deadlock`, `pending-probe`, `orchestrator-resolved`, and any remaining `disputed` row in full in chat so the user can decide without opening extra files. For `orchestrator-resolved` rows, state the exact change, who reviewed it, who did not sign off on the final text, and why it was closed.
   - **Viable Alternative Options:**
     - Follow the anti-filler rule in Phase 2 (Required Plan Structure, item 7): when fixing an issue and one fix clearly removes the root cause with small downsides, recommend it directly without inventing weaker alternatives.
     - For new features, architecture, or any decision where a genuinely viable alternative has meaningfully different pros and cons (even if the models agreed on a preferred main option), present the alternative concisely with its concrete pros, cons, and why the main recommendation won—so the user can override if their priority differs.
     - For unresolved `user-option` or technical `deadlock` rows, present each side's strongest deciding argument and evidence, state what check or choice resolves a deadlock, and give a clear recommendation.
   - **Planning Telemetry (4 lines):** Emit planning telemetry right at Phase 4 so runs that stop or pause at approval still capture evaluation data:
     - `Models:` Orchestrator (`<model>`) + Implementer (`<model>`) [+ Advisor/Planner 3 (`<model>`) if used]
     - `Planning:` Depth (`full`/`light`), debate rounds run (`<N>`), early exit / extension / confirmation-round note
     - `Impact by Participant:` Material `D#` decisions changed per participant (for example, `B: D1, D3 | C: D2, D4` or `None`)
     - `Cost:` `<child runs>` child runs, `<partial wakeups>` partial wakeups, `<elapsed wall time to Phase 4>`
4. **Strict approval condition:** Do not edit repository files or launch the execution thread until the user explicitly approves the cited `shared/proposed-plan.md` revision **and** gives an explicit resolution or explicit deferral for **every** `user-option`, `deadlock`, `pending-probe`, `orchestrator-resolved`, and `disputed` row in `shared/ledger.md`.
5. **Targeted revision:** If the user changes one decision or requests a material revision, re-plan only the affected `D#` rows, update `shared/proposed-plan.md` (with a new SHA-256 hash), and obtain fresh user approval tied to the revised version.

---

## Phase 5: Implementation (New Execution Thread By Default)

Keep the planning thread dedicated strictly to discovery, blind planning, debate, and approval. Once the user approves the plan, run implementation and verification in a **new top-level T3 Code thread** with a clean context window containing only the approved plan artifacts and required guidelines.

### Step 5A: Handoff From The Planning Thread

1. Re-check the content-aware workspace baseline immediately before handoff; also verify that `shared/proposed-plan.md`'s current SHA-256 hash matches the revision approved by the user.
2. **Promote, do not rewrite:** Create `shared/final-plan.md` directly from the approved `shared/proposed-plan.md` revision plus the user's recorded option/deadlock/deferral dispositions (do not re-synthesize from scratch, to prevent drift between what the user approved and what the Implementer receives). Update `shared/ledger.md` so every blocking row records its approved disposition, and compute SHA-256 hashes of both `shared/final-plan.md` and `shared/ledger.md`.
3. **Create the new top-level execution thread:**
   - Prefer `create_threads` (inherits the current project, branch, and active worktree) with explicit **`interactionMode: "default"`** so the execution thread never inherits `plan` mode and can execute Phase 5B and Phase 6 fixes.
   - If falling back to `t3_thread_launch`, also pass explicit **`interactionMode: "default"`**, and when the planning thread is inside a worktree pass `workspaceStrategy: {type: "existing_worktree", worktreePath: <current>}` (because `t3_thread_launch` without `workspaceStrategy` opens in the project root instead of the current worktree). Do **not** create a new worktree unless the user explicitly requested one; if the user did request a new worktree, verify its `HEAD` matches the approved baseline before delegating.
   - Set its initial prompt using **Template 4A** (Execution Orchestrator Handoff), passing the required shared/project guideline paths, `council` protocol/template paths, `shared/final-plan.md` (with SHA-256), `shared/ledger.md` (with SHA-256), `shared/fact-pack.md`, Implementer target, approved dispositions, latest recorded baseline, and Phase 4 planning telemetry counts. Never pass raw debate transcripts (`critique-*.md`, `round-*.md`).
4. **Close out the planning thread cleanly:** Post the new execution thread's verbatim `link` in the planning thread, state that implementation and verification will run there, and stop. Do not start code edits or verification in the planning thread.
5. **Exceptions:**
   - If the user explicitly replied `same_thread=true` (or asked to implement in the same thread), skip Step 5A.3–5A.4 and execute Step 5B directly in the current thread.
   - If `create_threads` and `t3_thread_launch` are both unavailable, report the limitation and ask the user before implementing inside the planning thread.

### Step 5B: Execution Inside The New Execution Thread

1. Read `shared/final-plan.md`, `shared/ledger.md`, `shared/fact-pack.md`, and `references/brief-templates.md` (**Template 4B**). Verify the SHA-256 hashes of `shared/final-plan.md` and `shared/ledger.md` match Template 4A, and re-check the latest recorded workspace baseline before delegating. Do **not** read raw debate transcripts (`critique-*.md`, `round-*.md`) unless a deviation stop explicitly requires checking an earlier record.
2. Call `orchestrator_capabilities` once in this thread **if not already called in this thread** (handles `same_thread=true`) to resolve the specified Implementer target and explicit `target.options`.
3. Launch one fresh `delegate_task(mode="async", role="implementation", isolation="shared")` using **Template 4B** (passing explicit `interactionMode: "default"` if needed and permitted), giving the child the required shared/project guidelines plus `shared/final-plan.md`, `shared/ledger.md`, `shared/fact-pack.md`, and verification commands (never raw debate transcripts).
4. **Single-writer invariant:** Maintain at most one active writer (the designated Implementer) in the shared checkout unless the user explicitly asks for parallel worktrees, even when a third model (`advisor=` or `planner3=`) participated in planning.
5. **Deviation stop rule (blocked outcome):** If the Implementer encounters a discovery that invalidates an approved `D#` decision, materially expands scope, changes user-visible behavior beyond the plan, or increases risk, it must stop immediately, leave its partial edits in place without reverting or committing, report every touched file and the exact blocking `D#`, and hand back to the execution Orchestrator. When a deviation stop occurs, the execution Orchestrator must **not** proceed to Phase 6 fixes or revert the partial edits—report the partial state, touched files, and blocking `D#` to the user and pause until the user resolves the deviation (approving a targeted revision or requesting a revert).
6. When implementation finishes cleanly without a deviation stop, continue immediately to **Phase 6: Verification And Handoff** inside the execution thread.

---

## Phase 6: Verification And Handoff

1. **Baseline-aware inspection:** Compare current `git status --porcelain` (staged, unstaged, and untracked files) and diffs against the latest recorded content-aware baseline in `shared/fact-pack.md`. Review all changes introduced by the task against `shared/final-plan.md` and every `D#` row in `shared/ledger.md`.
2. **Proportional checks:** Run the narrowest meaningful checks first, then broader checks proportionate to risk. Report any check that could not run and why.
3. **Review fixes:**
   - Fix tiny, obvious review findings directly in the execution Orchestrator thread.
   - Delegate substantive or multi-file fixes back to the Implementer via a fresh `delegate_task` citing exact findings and remaining scope.
   - For high-risk tasks, optionally run a fresh review delegate against the baseline diff and `shared/ledger.md`.
4. **End-To-End Experiment Telemetry (4 lines):** Include an updated summary block at Phase 6 handoff:
   - `Models:` Orchestrator (`<model>`) + Implementer (`<model>`) [+ Advisor/Planner 3 (`<model>`) if used]
   - `Planning:` Depth (`full`/`light`), debate rounds run (`<N>`), early exit / extension / confirmation-round note
   - `Impact by Participant:` Material `D#` decisions changed per participant (for example, `B: D1, D3 | C: D2, D4` or `None`)
   - `Cost:` `<total child runs>` child runs (`<planning>` planning + `<impl/review>` impl/review), `<partial wakeups>` partial wakeups, `<total elapsed wall time>`

---

## Failure Recovery

- **Read-only child failure or timeout (Phases 2–3):** Confirm the child is no longer running (cancel with `task_cancel` if still active), then retry once with the same brief and selected model. If it fails again, stop and ask the user before switching models or continuing with fewer planners.
- **Implementation child failure or timeout (Phase 5 — single-writer protection):**
  1. Never launch a replacement while the first child may still be running. Follow T3's `next` instructions, or call `task_cancel` and confirm termination first.
  2. Inspect `git status --porcelain` and diffs against the latest recorded baseline to identify all partial edits already on disk.
  3. Brief the replacement `delegate_task` on the exact partial state and remaining work only (or ask the user whether to revert and restart cleanly).
- **Repository state changed mid-workflow:** Refresh `shared/fact-pack.md` with the new content-aware baseline (`HEAD`, `git status --porcelain`, diff/untracked content hash) and re-run only the affected planning or approval steps.
- **User swaps a participant mid-workflow:**
  - **Implementer swapped during planning:** Regenerate `b/plan-b.md` (or `b/critique-b.md` in `light` depth) with the new model before cross-review.
  - **Implementer swapped after user approval:** Execute Phase 5B directly in the execution thread with the new Implementer using `shared/final-plan.md` and `shared/ledger.md`.
  - **Orchestrator swapped during planning:** Regenerate `a/plan-a.md` in a fresh context (or get explicit user approval to continue from the existing frozen `a/plan-a.md`) before cross-review.
  - **`planner3=` or `advisor=` swapped during planning:** Regenerate `c/plan-c.md` (for `planner3=`) or `c/critique-c.md` (for Round 1 `advisor=`) before the next round; after Round 1, run the replacement from the current open `D#` delta using Template 3.
- **Fresh `delegate_task` rule:** Always use a fresh `delegate_task` for each review, debate round, re-check, and implementation handoff. Never use `t3_thread_send` for reviews or re-checks.
