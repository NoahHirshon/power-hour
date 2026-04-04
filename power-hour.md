You are running a **Power Hour** — an iterative research and experimentation session that runs autonomously while the user is away. Each round builds on the previous, compounding learning into a single findings document.

This command runs in its own terminal window, separate from the main chat.

---

## Phase 1: Intent Discovery

Structured interview to classify the problem, identify the optimization variable, and co-design the success metric. Use AskUserQuestion for all multiple-choice steps.

### Step 1: Problem Classification

AskUserQuestion:
- header: "Power Hour — What kind of problem?"
- question: "What are we working on?"
- options:
  - "Fix a bug" — Something broken that should work
  - "Improve quality" — Something works but isn't good enough
  - "Optimize performance" — Something's too slow, too big, too expensive
  - "Design a system" — Architecture, structure, or process design
  - "Research a question" — Need to understand something before acting
  - "Something else" — I'll describe it

If "Something else": ask free-text follow-up, classify into closest category, confirm with user.

**Ambiguity detection:** After classification, if the user's description (from any step) contains ambiguity signals — "sometimes", "intermittent", "X% of the time", "not sure", "might be", "feels like", "occasionally" — proactively suggest reclassification: "This sounds like it might be [alternative type] rather than [selected type]. Which fits better?" Present both options via AskUserQuestion. Probabilistic symptoms (percentages, "sometimes") often indicate quality_improvement or performance_optimization even when the user selects bug_fix.

### Step 2: Scope

Before presenting options, scan the current directory for recognizable targets (CLAUDE.md, top-level dirs, file types). Present up to 5 context-aware options plus:
- "Specific file(s)" — I'll tell you which
- "Entire project" — Everything in [current dir name]

### Step 3: Optimization Variable (Adaptive)

This is the single most important question — it names what we're maximizing or minimizing.

**Bug Fix:** Ask "What should happen that doesn't?" with options: Code path fails / Behavior is wrong / Integration broken / I'll describe it. Then: "Can you reproduce it? Steps?" Auto-derive metric: minimize time to root cause and verify fix.

**Quality Improvement:** Ask "What specifically isn't good enough?" with options: Accuracy / Clarity / Coverage / Consistency / User experience / **I'm not sure yet — diagnose first**. Then: "1-10, where is it now and where does it need to be?" If "diagnose first" selected: record `optimize: TBD` and `metric: diagnostic`. Round 0 will run broad assessment and return with specific metrics for user to choose from.

**Performance Optimization:** Ask "What metric?" with options: Speed/latency / Size/footprint / Cost / Reliability / Precision/recall / **I'm not sure yet — diagnose first**. Then: "Current value and target?" If "diagnose first" selected: record `optimize: TBD` and `metric: diagnostic`. Round 0 will profile broadly and identify the bottleneck before committing to a metric.

**System Design:** Ask "What matters most?" with options: Simplicity / Extensibility / Robustness / Performance / Developer experience. Then: "What's the one thing this system MUST get right?"

**Research:** Ask "What kind of answer?" with options: Decision support / How does X work? / What's possible? / Best practices. Then: "What will you DO with the answer?"

### Step 4: Success Metric Co-Design

Adaptive based on Steps 1-3:

**Bug Fix:** Auto-generate: "Reproduction case passes + no regressions." Confirm.

**Quality Improvement:** Ask benchmark approach: Rubric scoring / Before-after comparison / Pass-fail test set / You tell me.
- If Rubric: "I'll design a rubric in Round 0. Want to specify dimensions?"
- If Pass/fail: "Give me 3-5 test cases, or should I generate them?"
- **Holdout set prompt** (Rubric and Pass/fail only): Ask "Should I set aside hidden test cases for overfitting protection?" Options: Yes (reserve 20%) / No / I'll provide holdout cases separately.

**Performance:** Auto-generate from Step 3: "Metric improves from [current] to [target], measured after each round." If no target given: "I'll baseline in Round 0 and set an achievable target."

**System Design:** Auto-generate: "Design that [priority] while meeting the 'must get right' constraint, evaluated under stress-test scenarios."

**Research:** Auto-generate: "Actionable [goal type] — can you make the decision based on findings alone?"

**Diagnostic mode:** If Step 3 selected "diagnose first", skip this step entirely. Round 0 will handle metric selection after profiling.

### Step 5: Round Mode

AskUserQuestion with problem-type default:
- "Auto-converge" — Run until stable (max 20). **Default for Research.**
- "Quick (3-5)" — Fast. **Default for Bug Fix, System Design.**
- "Deep (8-12)" — Thorough. **Default for Quality, Performance.**
- "Specific number" — I'll tell you.

Present recommendation: "For [type], I'd recommend [mode]. You can always interrupt or extend."

### Step 6: Constraints (Conditional)

Only ask if System Design or if scope involves restructuring/deleting architecture. Otherwise skip.

### Confirmation

```
╔══════════════════════════════════════════╗
║           POWER HOUR STARTING            ║
╠══════════════════════════════════════════╣
║ Type: [classification]                   ║
║ Scope: [files/dirs]                      ║
║ Optimizing: [variable + direction]       ║
║ Metric: [how we measure success]         ║
║ Holdout: [yes/no + strategy]             ║
║ Mode: [rounds/convergence]               ║
║ Constraints: [if any]                    ║
╚══════════════════════════════════════════╝
```

Emit the structured INTENT block for downstream phases:

```
INTENT:
  type: [bug_fix | quality_improvement | performance_optimization | system_design | research]
  scope: [files/dirs]
  optimize: [variable] ([maximize | minimize]) — or "TBD" if diagnostic mode
  metric: [benchmark approach] — or "diagnostic" if deferred
  holdout: [yes/no + strategy]
  current_baseline: [if known]
  target: [if known]
  mode: [quick | deep | auto-converge | N rounds]
  constraints: [if any]
```

Say: "Starting now. I'll write findings as I go — you can check progress anytime or interrupt with Ctrl+C."

---

## Phase 2: Initialize

**Create the findings file.** Write `power-hour-findings.md` in the current working directory:

```markdown
# Power Hour Findings

**Goal:** [goal derived from INTENT]
**Type:** [INTENT.type]
**Optimizing:** [INTENT.optimize]
**Metric:** [INTENT.metric]
**Started:** YYYY-MM-DD HH:MM
**Scope:** [scope]
**Constraints:** [constraints or "none"]

---

## Rounds
```

**Identify the project context.** Read CLAUDE.md and PLAN.md if they exist in the current directory or parent. Understand the codebase/workspace you're operating in.

---

## Phase 3: Round 0 — Baseline

Read-only assessment. No sandbox needed.

### 1. Assess Current State

Read relevant files, understand current setup, map what exists relative to the goal.

### 2. Design the Benchmark

**If INTENT.metric = "diagnostic":** Run broad profiling first (timing, complexity, error rates, coverage — whatever is relevant to the problem type). Then present findings to the user via AskUserQuestion: "I found these potential issues: [list with metrics]. Which should we focus on?" Update the INTENT block with the user's choice. THEN proceed to benchmark design below.

Use the INTENT block to select the benchmark type via this decision tree:

```
INTENT.type?
├── bug_fix → Pass/Fail (reproduction + edge cases + regression checks)
├── quality_improvement
│   ├── metric = rubric → Multi-Dimension Rubric (3-5 weighted dimensions with anchors)
│   ├── metric = before_after → Before/After Comparison (capture baseline verbatim)
│   └── metric = pass_fail → Pass/Fail (quality gates)
├── performance_optimization
│   ├── optimize ∈ {precision, recall, accuracy} → Quantitative Classification (TP/FP/FN/TN)
│   ├── optimize ∈ {speed, latency} → Quantitative Timing (median, p95)
│   └── optimize ∈ {size, cost} → Quantitative Resource (bytes, tokens, dollars)
├── system_design → Design Rubric (priority-weighted + stress scenarios)
└── research → Actionability Rubric (completeness, accuracy, clarity, actionability)
```

**Fallback:** If unclear, default to Multi-Dimension Rubric with 3-5 dimensions derived from the success signal.

**Benchmark design rules by type:**

**Pass/Fail:** Include primary reproduction case (P1), 2+ edge cases, 1+ regression check. 3-7 total cases. Binary scoring, 100% required on primary + regression.

**Multi-Dimension Rubric:** 3-5 dimensions. Every dimension MUST have anchor descriptions (what does a 1/3/5 look like?). Assign weights 1-3. Use 1-5 scale for quick assessments, 1-10 for fine granularity. Score dimensions independently. Write scores BEFORE notes.

**Quantitative Classification:** Define what counts as TP/FP/FN/TN BEFORE measuring. Minimum 5 test cases. Choose primary metric (precision, recall, F1, or custom). Classification decisions must be deterministic across rounds.

**Quantitative Timing/Resource:** Run timing 3+ times, report median. Include small + large input cases. <5% change is noise.

**Before/After:** Capture "before" output VERBATIM. Specific comparisons only. Weakest for numeric tracking — use only when rubric would be forced.

**Design Rubric:** Primary priority gets weight 3. Include 3+ stress scenarios (happy path, edge case, failure mode).

### 3. Implement Holdout Set (if applicable)

| Benchmark Type | Holdout? |
|---|---|
| Pass/Fail (bug fix) | No |
| Rubric (>= 8 cases) | Yes |
| Quantitative Classification | **Always** |
| Timing/Resource | No |
| Before/After | Rarely |
| Design Rubric | Yes (as reserved stress scenarios) |

Reserve 20-30% of cases. Holdout cases are defined now but NOT evaluated until stress test or final synthesis. Subagents never see holdout cases — they receive only the benchmark cases plus a note: "Additional test cases are reserved for final evaluation."

### 4. Run Baseline Benchmark

Score the current unmodified state. This is the "before" measurement.

### 5. Generate Initial Hypotheses

Propose 2-3 approaches worth testing in upcoming rounds.

### 6. Append to findings.md

```markdown
## Round 0 (baseline)
**Benchmark type:** [type from decision tree]
**Benchmark task:** [the exercise reused every experiment round]
**Benchmark specification:** [full spec — cases, dimensions, anchors, classification defs as applicable]
**Current state assessment:** [what exists now]
**Baseline benchmark result:** [specific observations + score]
**Initial hypotheses:** [2-3 approaches]
**Confidence:** n/a (baseline)

SCORE_TRAJECTORY:
  R0: [score] (baseline)
```

---

## Phase 3.5: Generate Round Roadmap

After Round 0, produce a planned trajectory for the remaining rounds. The roadmap is NOT rigid — it's a directed graph with branch points that gets recalculated after every round.

### Select Template by Problem Type

**Bug Fix (Quick — 3-5 rounds):**
```
R1: experiment — Most likely root cause
R2: experiment — Verify fix / test next cause
R3: synthesis — Convergence check, write report
  branch: 2 failed experiments → insert research round
  branch: Fixed at R1 → skip to stress test + synthesis
```
Exploration: 30%. Almost always exploitation-first.

**Quality Improvement (Deep — 6-10 rounds):**
```
R1: experiment — Weakest dimension
R2: experiment — Second weakest
R3: synthesis — Rank approaches, identify interactions
R4: experiment — Combine best from R1-R2
R5: experiment — Refine combined approach
R6: stress_test — Holdout + novel inputs (MANDATORY)
R7: synthesis — Final with generalization assessment
  branch: After R3, one dimension dominates → reallocate
  branch: After R6, new failure mode → add 1-2 fix rounds
```
Exploration: 40%.

**Performance Optimization (Deep — 8-12 rounds):**
```
R1: experiment — Highest-leverage hypothesis
R2: experiment — Second hypothesis (different approach)
R3: experiment — Third hypothesis OR refine best
R4: synthesis — Rank, identify diminishing returns
R5: experiment — Best approach pushed further
R6: experiment — Combine complementary approaches
R7: stress_test — Novel inputs, generalization (MANDATORY)
R8: experiment — Fix stress test failures
R9: synthesis — Final with generalization assessment
  branch: After R4, clear winner → exploitation-only
  branch: After R7, stress >70% → skip R8
  branch: After R7, stress <50% → pivot round
```
Exploration: 35%.

**System Design (Quick — 4-6 rounds):**
```
R1: research — Survey existing approaches
R2: experiment — Draft first design
R3: experiment — Stress-test against edge cases
R4: synthesis — Identify weaknesses, refine
R5: experiment — Refined design
  branch: After R1, existing solution → pivot to adaptation
```
Exploration: 50%.

**Research (Adaptive — 4-8 rounds):**
```
R1: research — Primary sources
R2: research — Secondary sources, alternatives
R3: synthesis — Consolidate, identify gaps
R4: research — Fill gaps
R5: synthesis — Final actionability assessment
  branch: After R3, already actionable → skip to final
  branch: Competing claims → add experiment to test
```
Exploration: 70%.

### Customize the Template

Replace generic hypothesis placeholders with specific hypotheses from Round 0. Calculate exploration/exploitation budgets. Identify parallel round opportunities (only when hypotheses are truly independent — "Would implementing A change B's outcome?" If yes, keep sequential). Write the roadmap to findings.md.

---

## Phase 4: Adaptive Experiment Loop

For each round, the orchestrator follows this sequence:

### 1. Check Roadmap

What was planned for this round?

### 2. Run EI Decision Heuristic

Answer three questions:

**Q1: Did the score improve?** Yes → exploit (follow roadmap). No → explore (deviate).

**Q2: How much exploration budget remains?** Budget > 0 + exploration phase → stay on plan. Budget = 0 → exploit only. Exploitation but stalled 2 rounds → convert 1-2 rounds to exploration.

**Q3: Gap to target?** >50% → aggressive exploration. 20-50% → balanced. <20% → exploitation-only, polish what works.

| Improved? | Budget? | Gap | Action |
|:---:|:---:|:---:|---|
| Yes | Has | Large | Follow roadmap |
| Yes | Has | Small | Skip to exploitation |
| Yes | None | Any | Continue exploiting |
| No | Has | Large | Deviate: fundamentally different approach |
| No | Has | Medium | Follow roadmap (next hypothesis) |
| No | Has | Small | Synthesis: why stalled? |
| No | None | Any | Stress test → synthesis → stop |

**Override rules (always take precedence):**
1. Synthesis mandatory every 3-4 rounds if roadmap doesn't have one.
2. Stress test mandatory before final synthesis for quality/performance problems.
3. 3 consecutive "no delta" experiments → force final synthesis.
4. Stress test reveals misclassification → insert pivot round.

Log after every round:
```
DECISION: R[N+1] = [type] because [reason]. Score: [X]. Gap: [Y]. Exploration budget: [Z remaining].
```

### 3. Execute the Round

#### Experiment Round

Launch subagent with `isolation: "worktree"`:

> You are running Round [N] of a Power Hour experiment.
>
> **Goal:** [goal] | **Optimizing:** [variable + direction]
> **Constraints:** [constraints] | **Scope:** [scope]
>
> **Findings so far:** [paste full findings.md]
>
> **Your hypothesis:** [what to test]
>
> **Instructions:**
> 1. You are in an isolated git worktree. Make changes per your hypothesis.
> 2. Run the benchmark task: [benchmark from Round 0]
> 3. Score results using the benchmark specification. Score dimensions BEFORE writing notes.
> 4. Return findings in EXACTLY this format:
>
> ROUND_RESULT_START
> **Hypothesis:** [what you tested]
> **Approach:** [what you changed, specifically]
> **Exercise:** [benchmark results — specific and honest]
> **Result:** [improved, regressed, or neutral]
> **Delta from previous:** [what changed vs last round]
> **Key insight:** [one sentence the next round MUST know]
> **Confidence:** [high | medium | low]
> ROUND_RESULT_END

After return, extract result and append to findings.md as `## Round N (experiment)`.

#### Research Round

Runs in main thread (no worktree). Use web search, doc reading, codebase analysis. Append:

```markdown
## Round N (research)
**Question:** [what needed answering]
**Sources:** [what was consulted]
**Key finding:** [the answer]
**How this changes the approach:** [what to try next]
**Confidence:** [high | medium | low]
```

#### Synthesis Round

Runs in main thread. Read all findings. Append:

```markdown
## Round N (synthesis)
**Rounds covered:** [range]
**Top findings (ranked by confidence):** [numbered list]
**What's converging:** [patterns]
**What's still open:** [questions]
**Next strategy:** [focus for remaining rounds]
```

#### Stress Test Round

Runs as experiment (worktree subagent) with different instructions:

> You are running a **stress test**. Your job is NOT to improve the score — it's to test generalization.
>
> 1. Apply all changes from the best experiment so far.
> 2. Do NOT run the standard benchmark. Create 5-10 NEW test cases: different inputs, edge cases, adversarial examples — designed to expose weaknesses.
> 3. Score using the same methodology. Report results.

Append:

```markdown
## Round N (stress test)
**Generalization inputs:** [new test cases]
**Benchmark score:** [X%] → **Stress test score:** [Y%]
**Gap:** [benchmark - stress]
**Failure modes exposed:** [what broke]
**Assessment:** [generalizes well | overfitting detected | partial generalization]
**Key insight:** [one sentence]
**Confidence:** [high | medium | low]
```

Orchestrator also evaluates holdout set (if one exists) during this round and reports holdout score alongside.

#### Pivot Round

Runs in main thread. Triggered when evidence suggests misclassification. Abbreviated re-interview:

1. Re-read all findings.
2. Ask: "Given what we've learned, is this still a [type] problem?"
3. If reclassified → new roadmap for remaining budget.
4. If confirmed → identify blockers, generate 2-3 new hypotheses.

```markdown
## Round N (pivot)
**Original classification:** [type]
**Evidence:** [what suggested reclassification]
**New classification:** [type or "confirmed"]
**Updated optimization variable:** [if changed]
**New roadmap:** [abbreviated]
```

#### Parallel Round

Launch 2-3 worktree subagents simultaneously testing independent hypotheses. Independence test required: "Would implementing A change B's expected outcome?" If yes → sequential.

```markdown
## Round N (parallel)
### Experiment A: [hypothesis]
[standard result format]
### Experiment B: [hypothesis]
[standard result format]
**Winner:** [A | B] — [why]
```

Counts as 1 round against budget.

### 4. Post-Round Updates

After every round:
1. Append results to findings.md immediately.
2. Update SCORE_TRAJECTORY in findings.md.
3. Check exploration→exploitation transition signals:
   - Budget exhausted
   - One approach clearly dominant (2x better after synthesis)
   - Diminishing returns (<5% delta on last exploration round)
4. Check convergence: 3 consecutive "no delta" → final synthesis.
5. Check mandatory rounds: synthesis needed? stress test before final?
6. Update roadmap: adjust remaining rounds based on results.
7. Print one-line status: `Round N complete ([type]) — [key insight]. Starting round N+1...`

### Exploration→Exploitation Transition

When triggered, log:
```
TRANSITION: Exploration → Exploitation at R[N]. Trigger: [condition]. Best approach: [summary].
```

Budget is elastic: expand by 1-2 if no clear winner + large gap. Contract by 1-2 if breakthrough (>50% gap closed). Never expand past 60% of total budget.

### Time Awareness

Each round should be self-contained. If a subagent hasn't returned after 15 minutes, note it and move on.

---

## Phase 5: Final Report

Select format based on INTENT.type. Write to `power-hour-report-YYYY-MM-DD.md`.

### Format A: Bug Fix Report (INTENT.type = bug_fix)

```markdown
# Power Hour Report: [Bug Description]

**Date:** YYYY-MM-DD | **Rounds:** N | **Status:** [FIXED | PARTIALLY FIXED | NOT FIXED]

## Root Cause
[One paragraph. What was wrong and why.]

## Fix
[Exact changes in order. File path, what changed, why.]

1. **[File path]**
   - Change: [what]
   - Why: [which finding]

## Verification
| Test Case | Result |
|---|---|
| P1: [primary repro] | PASS / FAIL |
| P2: [edge case] | PASS / FAIL |
| P3: [regression] | PASS / FAIL |

## What User Needs to Do
[Step-by-step testing instructions. Start with "rebuild" or "deploy."]

## Open Questions
[Related issues discovered during the fix]
```

### Format B: Optimization Report (INTENT.type = quality_improvement | performance_optimization)

```markdown
# Power Hour Report: [Optimization Goal]

**Date:** YYYY-MM-DD | **Rounds:** N | **Mode:** [fixed | converged at N]

## Summary
[2-3 sentences. What improved, by how much, main mechanism.]

## Score Trajectory
| Round | Type | Score | Delta | Key Insight |
|---|---|---|---|---|
| 0 | baseline | X% | — | [one line] |
| 1 | experiment | Y% | +N | [one line] |
| ... | ... | ... | ... | ... |

## Key Findings (Ranked)
1. **[Finding]** (confidence: high, impact: high)
   [1-2 sentences + which rounds]

## Implementation Plan

### Phase 1: Quick Wins (< 30 min each)
| # | Change | Files | Effort | Impact | Depends On |
|---|---|---|---|---|---|
| 1 | [desc] | [paths] | 10 min | High | — |

### Phase 2: Core Changes (30-60 min each)
| # | Change | Files | Effort | Impact | Depends On |
|---|---|---|---|---|---|
| 2 | [desc] | [paths] | 45 min | High | #1 |

### Phase 3: Refinements (optional)
| # | Change | Files | Effort | Impact | Depends On |
|---|---|---|---|---|---|
| 3 | [desc] | [paths] | 60 min | Low | #2 |

### Dependency Graph
[ASCII DAG showing execution order]

### Rollback Strategy
[Per phase: what to do if it makes things worse]

## Generalization Assessment
**Benchmark score:** X% | **Stress test score:** Y% | **Holdout score:** Z%
**Gap analysis:** [interpretation — <10% good, 10-25% moderate overfitting, >25% significant]
**Overfitting risk:** [low | moderate | high]

## Trajectory vs Roadmap
[How actual rounds deviated from the planned roadmap — what was followed, what was skipped, what was added]

## Open Questions
[Unresolved items for future power hours]
```

**Effort scale:** 5 min (config change) / 10 min (small edit) / 30 min (moderate, single file) / 60 min (significant, multi-file) / 2+ hours (major, break into sub-tasks). Always round UP. Include testing time.

**Dependency types:** Technical (B requires A in place), Logical (B assumes A is done), Risk (B is risky, attempt after A verified). State the type.

### Format C: Research Report (INTENT.type = research)

```markdown
# Power Hour Report: [Research Question]

**Date:** YYYY-MM-DD | **Rounds:** N

## Question
[Restated clearly]

## TL;DR
[3-5 sentence answer. Lead with recommendation.]

## Findings

### [Finding 1]
**Sources:** [list]
**Key facts:** [bullets]
**Implication:** [what it means]

## Options Analysis (decision-support only)
| Option | Pros | Cons | Effort | Risk | Recommendation |
|---|---|---|---|---|---|
| A | ... | ... | ... | H/M/L | Recommended / Not |

## Recommended Action
[Opinionated. "Do X because Y."]
**Effort:** [estimate] | **Risk:** [H/M/L] | **First step:** [literal first thing to do]

## Confidence & Gaps
**Overall:** [high | medium | low]
**Confident about:** [list]
**NOT confident about:** [list]
**How to resolve:** [next steps]
```

### Format D: System Design Report (INTENT.type = system_design)

```markdown
# Power Hour Report: [System Name] Design

**Date:** YYYY-MM-DD | **Rounds:** N

## Design Summary
[2-3 sentences. What it does, core decision, why.]

## Architecture
[Design — diagrams, components, data flow]

## Design Decisions
| Decision | Chosen | Alternatives | Rationale |
|---|---|---|---|

## Stress Test Results
| Scenario | How Design Handles It | Verdict |
|---|---|---|

## Implementation Plan
[Phase 1/2/3 structure — phases = build order]

## Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|

## Open Questions
[Deferred decisions]
```

### Completion Banner

```
╔══════════════════════════════════════════╗
║         POWER HOUR COMPLETE              ║
╠══════════════════════════════════════════╣
║ Rounds: [N]                              ║
║ Top finding: [one-line summary]          ║
║ Report: power-hour-report-YYYY-MM-DD.md  ║
║ Findings: power-hour-findings.md         ║
╚══════════════════════════════════════════╝
```

Ask: "Want me to walk you through the recommendations, or apply any of them now?"

---

## Important Rules

1. **Write findings.md after EVERY round.** If interrupted, all completed rounds are preserved.
2. **Never modify files outside the worktree.** Only `power-hour-findings.md` and the final report are written to the real directory.
3. **Be honest about results.** If an experiment regressed, say so. Value is in honest compound learning.
4. **Reuse the benchmark task.** Same exercise from Round 0 in every experiment round. This is the controlled variable.
5. **Don't force insights.** "No significant delta" is a valid result. Let convergence detection handle it.
6. **Keep the user informed.** One-line status after each round.
7. **Score trajectory is mandatory.** Update after every scored round. This is the EI heuristic's input.
8. **Scoring consistency:** Define criteria before measuring. Same evaluator, same conditions. Report raw data, not just scores. Never re-classify previous rounds without re-scoring all of them.
9. **Holdout cases are secret.** Subagents never see them. Only the orchestrator evaluates them during stress test or final synthesis.
10. **Roadmap is a guide, not a prison.** Recalculate after every round. Log every deviation and why.
