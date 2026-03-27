# Power Hour

Iterative sandbox research for [Claude Code](https://claude.com/claude-code). Inspired by [Karpathy's autoresearch](https://github.com/karpathy/autoresearch).

Run experiments in isolated git worktrees, compound learning across rounds, walk away and come back to a findings report with opinionated recommendations.

## What it does

Power Hour runs a loop of research and experimentation rounds inside sandboxed git worktrees. Each round builds on the findings of the previous one. When you come back, you get a single markdown report with ranked findings and concrete recommendations.

**Round types** (the agent picks the right one each round):
- **Baseline** — Assess current state, design a benchmark task
- **Experiment** — Make changes in a sandbox, run the benchmark, log results
- **Research** — Web search, doc reading, codebase analysis when stuck
- **Synthesis** — Compress findings, identify convergence, adjust strategy

**Key design choices:**
- **Sandbox isolation** — Experiments run in git worktrees. Your real files are never touched.
- **Compound learning** — A `findings.md` file grows across rounds. Each round reads all prior findings before starting.
- **Convergence detection** — Auto-stops when 3 consecutive rounds produce no new insights.
- **Interrupt-safe** — Findings are written after every round, not just at the end.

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

It asks 4 setup questions:

1. **Goal** — What do you want to research or improve?
2. **Scope** — What files or directories are in play?
3. **Success signal** — How would you know it worked?
4. **Mode** — Fixed rounds or run until convergence?

Then it runs autonomously. Walk away, come back to:
- `power-hour-findings.md` — Round-by-round experimental log
- `power-hour-report-YYYY-MM-DD.md` — Consolidated findings with ranked recommendations

## Example

```
/power-hour

> What do you want to research or improve?
"Find the optimal session start context — minimum files for maximum agent effectiveness"

> Scope?
"CLAUDE.md, all config files, memory directory"

> Success signal?
"A fresh agent should orient and start productive work within 30 seconds"

> Mode?
convergence
```

The agent then:
1. Baselines the current setup
2. Designs a benchmark task (e.g., "navigate from file A to accomplish task B")
3. Runs experiments — each modifying the setup, running the benchmark, logging results
4. Converges on recommendations when rounds stop producing new insights

## How it works

The command uses Claude Code's [Agent tool](https://docs.anthropic.com/en/docs/claude-code) with `isolation: "worktree"` to create sandboxed environments for each experiment. The orchestrator (main thread) manages the experiment loop and findings. Workers (subagents) execute experiments in isolated worktrees and return structured results.

```
Orchestrator (main thread)
  ├── Round 0: Baseline (read-only assessment + benchmark design)
  ├── Round 1: Experiment (worktree) → findings.md
  ├── Round 2: Experiment (worktree) → findings.md
  ├── Round 3: Research (web search) → findings.md
  ├── Round 4: Synthesis → findings.md
  ├── Round 5: Experiment (worktree) → findings.md
  ├── ... (until convergence or round limit)
  └── Final Report → power-hour-report.md
```

## Output format

Each round logs a structured entry to `findings.md`:

```markdown
## Round N (experiment)
**Hypothesis:** What was being tested
**Approach:** What was changed
**Exercise:** Benchmark task results
**Result:** What happened
**Delta from previous:** What changed vs last round
**Key insight:** One sentence for the next round
**Confidence:** high | medium | low
```

The final report ranks all findings by confidence and produces a prioritized list of recommended changes.

## Requirements

- [Claude Code](https://claude.com/claude-code) (v2.1+)
- A git repository (worktree isolation requires git)
- `--dangerously-skip-permissions` flag (so it can run unattended)

## License

MIT
