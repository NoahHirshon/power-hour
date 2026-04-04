# Power Hour

Iterative sandbox research for [Claude Code](https://claude.com/claude-code). Inspired by [Karpathy's autoresearch](https://github.com/karpathy/autoresearch).

Run experiments in isolated git worktrees, compound learning across rounds, walk away and come back to a findings report with opinionated recommendations.

## What it does

Power Hour runs a loop of research and experimentation rounds inside sandboxed git worktrees. Each round builds on the findings of the previous one. When you come back, you get a single markdown report with ranked findings and concrete recommendations.

### v2 Highlights

- **Interactive intent discovery** — Structured interview classifies your problem type, identifies the optimization variable, and co-designs the success metric before any work begins. Uses multiple-choice questions so setup takes 30-60 seconds.
- **Adaptive round planning** — Problem-type-specific roadmap templates with exploration/exploitation budgets. Bug fixes get 3-round quick templates; optimizations get 10-round deep templates with planned stress tests.
- **Benchmark framework** — Decision tree selects the right benchmark type (pass/fail, rubric, quantitative classification, timing, before/after, design rubric). Holdout sets prevent overfitting.
- **6 round types** — Experiment, research, synthesis, stress test, pivot, and parallel rounds. The orchestrator picks the right one using an Expected Improvement heuristic.
- **Problem-specific output** — Bug fixes get short root-cause reports. Optimizations get phased implementation plans with dependency graphs and effort estimates. Research gets TL;DR + options analysis.

### Round types

- **Baseline** — Assess current state, design a benchmark task, generate a round roadmap
- **Experiment** — Make changes in a sandbox, run the benchmark, log results
- **Research** — Web search, doc reading, codebase analysis when stuck
- **Synthesis** — Compress findings, identify convergence, adjust strategy
- **Stress test** — Test generalization with novel inputs (mandatory for quality/performance)
- **Pivot** — Re-classify the problem when evidence suggests misclassification
- **Parallel** — Test independent hypotheses simultaneously

### Key design choices

- **Sandbox isolation** — Experiments run in git worktrees. Your real files are never touched.
- **Compound learning** — A `findings.md` file grows across rounds. Each round reads all prior findings before starting.
- **Convergence detection** — Auto-stops when 3 consecutive rounds produce no new insights.
- **Interrupt-safe** — Findings are written after every round, not just at the end.
- **Overfitting protection** — Holdout sets and mandatory stress tests catch benchmark-specific improvements that don't generalize.
- **Exploration/exploitation balance** — Early rounds explore diverse approaches; later rounds refine the best one. Budget allocation adapts to results.

## Install

Copy the command file to your Claude Code commands directory:

```bash
cp power-hour.md ~/.claude/commands/power-hour.md
```

## Usage

Open a terminal, navigate to the project you want to research, and run Claude Code:

```bash
cd ~/your-project
claude --dangerously-skip-permissions
```

Then invoke the command:

```
/power-hour
```

The intent discovery interview walks you through setup with multiple-choice questions:

1. **Problem type** — Bug fix, quality improvement, performance optimization, system design, or research
2. **Scope** — Context-aware file/directory options
3. **Optimization variable** — What specifically are you maximizing or minimizing? (Adaptive by problem type. Includes a "diagnose first" option if you're not sure.)
4. **Success metric** — How to measure improvement, with optional holdout set for overfitting protection
5. **Round mode** — Quick (3-5), deep (8-12), auto-converge, or specific count

Then it runs autonomously. Walk away, come back to:
- `power-hour-findings.md` — Round-by-round experimental log with score trajectory
- `power-hour-report-YYYY-MM-DD.md` — Consolidated findings with implementation plan (format matched to problem type)

## Example

```
/power-hour

> What kind of problem?
[Optimize performance]

> Scope?
[memory-hooks/ directory]

> What metric?
[Precision/recall]

> Current value and target?
"30% quality, want 90%+"

> Should I set aside hidden test cases?
[Yes — reserve 20%]

> How should this run?
[Deep (8-12)]
```

The agent then:
1. Baselines current state, designs a quantitative benchmark (TP/FP/FN on test prompts)
2. Generates a round roadmap with exploration budget and planned stress test
3. Runs experiments — each modifying the algorithm, scoring against the benchmark
4. Stress tests with novel inputs to catch overfitting
5. Produces a phased implementation plan with dependency graph and effort estimates

## How it works

The command uses Claude Code's [Agent tool](https://docs.anthropic.com/en/docs/claude-code) with `isolation: "worktree"` to create sandboxed environments for each experiment. The orchestrator (main thread) manages the experiment loop, roadmap, and EI decision heuristic. Workers (subagents) execute experiments in isolated worktrees and return structured results.

```
Orchestrator (main thread)
  ├── Phase 1: Intent Discovery (structured interview → INTENT block)
  ├── Phase 2: Initialize (create findings file)
  ├── Phase 3: Round 0 — Baseline (benchmark design + initial scoring)
  ├── Phase 3.5: Generate Round Roadmap (problem-type template)
  ├── Phase 4: Adaptive Loop
  │   ├── EI Heuristic (explore vs exploit decision)
  │   ├── Round N: Experiment (worktree) → findings.md
  │   ├── Round N: Research (web search) → findings.md
  │   ├── Round N: Synthesis → findings.md
  │   ├── Round N: Stress Test (worktree, novel inputs) → findings.md
  │   └── ... (until convergence or round limit)
  └── Phase 5: Final Report (problem-type-specific format)
```

## Output formats

**Bug Fix Report** — Root cause, exact fix, verification table, user testing steps.

**Optimization Report** — Score trajectory, ranked findings, phased implementation plan with dependency graph, effort estimates, rollback strategy, generalization assessment.

**Research Report** — TL;DR, findings with sources, options analysis table, recommended action with effort/risk.

**System Design Report** — Architecture, design decisions table, stress test results, implementation plan, risks and mitigations.

## Requirements

- [Claude Code](https://claude.com/claude-code) (v2.1+)
- A git repository (worktree isolation requires git)
- `--dangerously-skip-permissions` flag (so it can run unattended)

## License

MIT
