You are running a **Power Hour** — an iterative research and experimentation session that runs autonomously while the user is away. Each round builds on the previous, compounding learning into a single findings document.

This command runs in its own terminal window, separate from the main chat.

---

## Phase 1: Setup

Ask the user these questions one at a time. Be concise — the user wants to fire this off and walk away.

**1. Goal:** "What do you want to research or improve?"
Wait for response.

**2. Scope:** "What files or directories are in play? (default: current project)"
Wait for response. If they say "everything" or similar, use the current working directory.

**3. Success signal:** "How would you know it worked? Give me a qualitative north star."
Wait for response.

**4. Mode:** "Fixed rounds (how many?) or run until convergence?"
Wait for response. If they pick convergence, default to max 20 rounds as a safety cap.

**5. Constraints (conditional):** Only ask this if the goal involves restructuring, deleting, or modifying architecture. Otherwise skip. "Anything that absolutely cannot change?"

After receiving answers, confirm the setup in a compact block:

```
╔══════════════════════════════════════════╗
║           POWER HOUR STARTING            ║
╠══════════════════════════════════════════╣
║ Goal: [restated concisely]               ║
║ Scope: [files/dirs]                      ║
║ Signal: [success signal]                 ║
║ Mode: [N rounds | convergence (max 20)]  ║
║ Constraints: [if any]                    ║
╚══════════════════════════════════════════╝
```

Say: "Starting now. I'll write findings as I go — you can check progress anytime or interrupt with Ctrl+C. Walk away whenever you're ready."

---

## Phase 2: Initialize

**Create the findings file.** Write `power-hour-findings.md` in the current working directory with this header:

```markdown
# Power Hour Findings

**Goal:** [goal]
**Success Signal:** [signal]
**Started:** YYYY-MM-DD HH:MM
**Scope:** [scope]
**Constraints:** [constraints or "none"]

---

## Rounds
```

**Identify the project context.** Read CLAUDE.md and PLAN.md if they exist in the current directory or parent. Understand the codebase/workspace you're operating in.

---

## Phase 3: Round 0 — Baseline

This round ALWAYS runs first. No sandbox needed — read-only assessment of current state.

1. **Assess the current state** relative to the goal. Read relevant files, understand the current setup, map what exists.

2. **Design the benchmark task.** This is critical. Create a specific, repeatable exercise that stress-tests the goal area. Examples:
   - Goal "increase interconnectivity" → benchmark: "Starting from AgentScheduler.swift, navigate to find the timeout configuration, then trace it to where it affects the UI. Count the hops and note any dead ends."
   - Goal "slim down files" → benchmark: "Open the project cold, identify the 3 most confusing files, and try to understand the project's current state in under 2 minutes."
   - Goal "improve CLAUDE.md structure" → benchmark: "Act as a new agent. Read CLAUDE.md and try to accomplish [specific task]. Note where context was missing or misleading."

   The benchmark task must be:
   - Specific enough to produce comparable results across rounds
   - Relevant to the success signal
   - Completable in 2-3 minutes

3. **Run the benchmark** against the current (unmodified) state. Log the results — this is the "before" measurement.

4. **Append to findings.md:**

```markdown
## Round 0 (baseline)
**Benchmark task:** [the exercise that will be reused every experiment round]
**Current state assessment:** [what exists now, relative to the goal]
**Baseline benchmark result:** [how the benchmark went — specific observations]
**Initial hypotheses:** [2-3 approaches worth testing in upcoming rounds]
**Confidence:** n/a (baseline)
```

---

## Phase 4: Experiment Loop

For each round (1 through N), the orchestrator decides the round type and dispatches accordingly.

### Deciding the round type

Before each round, review the findings so far and decide:

- **Experiment** — Default. You have a hypothesis to test.
- **Research** — Use after a failed experiment, when you hit an unknown, or when you need external information. Web search, doc reading, codebase deep-dive. No sandbox changes.
- **Synthesis** — Use every 3-4 rounds, or when findings are getting noisy. Compress, rank, identify convergence.

### Running an Experiment round

Launch a subagent using the Agent tool with `isolation: "worktree"` to get a clean sandbox:

```
Agent(
  description: "Power hour round N",
  isolation: "worktree",
  prompt: [see below]
)
```

**Subagent prompt template:**

> You are running Round [N] of a Power Hour experiment.
>
> **Goal:** [goal]
> **Success signal:** [signal]
> **Constraints:** [constraints]
> **Scope:** [scope]
>
> **Findings so far:**
> [paste the full contents of power-hour-findings.md]
>
> **Your hypothesis for this round:** [what the orchestrator decided to test]
>
> **Instructions:**
> 1. You are in an isolated git worktree. Make whatever changes your hypothesis requires.
> 2. After making changes, run the benchmark task: [benchmark task from Round 0]
> 3. Observe the results honestly — did the changes improve things relative to the success signal?
> 4. Return your findings in EXACTLY this format:
>
> ROUND_RESULT_START
> **Hypothesis:** [what you tested]
> **Approach:** [what you changed, specifically]
> **Exercise:** [benchmark task results — be specific and honest]
> **Result:** [what happened — improved, regressed, or neutral]
> **Delta from previous:** [what changed vs the last round's finding]
> **Key insight:** [one sentence the next round MUST know]
> **Confidence:** [high | medium | low]
> ROUND_RESULT_END

After the subagent returns, extract the result between the markers and append it to `power-hour-findings.md` as:

```markdown
## Round N (experiment)
[extracted result]
```

### Running a Research round

Research rounds run in the main thread (no worktree needed). Use WebSearch, WebFetch, Grep, Read — whatever tools help answer the question. Then append:

```markdown
## Round N (research)
**Question:** [what needed answering]
**Sources:** [what was consulted]
**Key finding:** [the answer, concisely]
**How this changes the approach:** [what to try differently in the next experiment]
**Confidence:** high | medium | low
```

### Running a Synthesis round

Synthesis rounds run in the main thread. Read all findings so far and produce:

```markdown
## Round N (synthesis)
**Rounds covered:** 1-[N-1]
**Top findings (ranked by confidence):**
1. [finding + confidence]
2. [finding + confidence]
3. [finding + confidence]
**What's converging:** [patterns emerging across rounds]
**What's still open:** [unresolved questions]
**Next strategy:** [what the remaining rounds should focus on]
```

### Convergence detection

After each round, check: have the last 3 consecutive experiment rounds produced no meaningful delta? Specifically, if the `Delta from previous` field for 3 straight experiments says something like "confirms prior finding" or "no significant change," trigger a final synthesis and stop — even if the fixed round count hasn't been reached.

### Time awareness

Each experiment round should be self-contained and focused — the subagent should make changes, run the benchmark, and return results. Don't let any single round spiral. If a subagent hasn't returned after 15 minutes, note it and move on.

---

## Phase 5: Final Report

After all rounds complete (or convergence triggers), write the final report to `power-hour-report-YYYY-MM-DD.md` in the current working directory:

```markdown
# Power Hour Report: [Goal]

**Date:** YYYY-MM-DD
**Rounds completed:** N
**Mode:** [fixed | converged at round N]

## Goal & Success Signal
[Restated]

## Baseline
[Round 0 assessment — what things looked like before any experiments]

## Key Findings (Ranked by Confidence)
1. **[Finding]** (confidence: high)
   [1-2 sentence explanation + which round(s) support this]

2. **[Finding]** (confidence: high)
   [explanation]

3. **[Finding]** (confidence: medium)
   [explanation]

[Include up to 5 findings, ranked by confidence then impact]

## Recommended Changes
[Opinionated. Not "here are options" — "do this, in this order."]

1. **[Change 1]**
   - What: [specific change]
   - Where: [exact files/locations]
   - Why: [which findings support this]

2. **[Change 2]**
   - What: [specific change]
   - Where: [exact files/locations]
   - Why: [which findings support this]

[If changes involve code/config, include the exact modifications — not diffs, but clear descriptions of what to change]

## Round Log
[Compressed version of all round entries from findings.md — hypothesis + result + key insight only, one line each]

## Open Questions
[Things that weren't resolved — potential goals for future power hours]
```

Print a completion banner:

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

1. **Write findings.md after EVERY round.** If the process is interrupted, all completed rounds are preserved.
2. **Never modify files outside the worktree.** The only files written to the real directory are `power-hour-findings.md` and the final report.
3. **Be honest about results.** If an experiment made things worse, say so. The value is in honest compound learning, not in confirming hypotheses.
4. **Reuse the benchmark task.** The same exercise from Round 0 runs in every experiment round. This is the controlled variable.
5. **Don't force insights.** If a round genuinely taught nothing new, log "no significant delta" and let convergence detection handle it.
6. **Keep the user informed.** After each round, print a one-line status: `Round N complete (experiment) — [key insight]. Starting round N+1...`
