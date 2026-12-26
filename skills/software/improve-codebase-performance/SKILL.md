---
name: improve-codebase-performance
description: Measure, fix and verify one performance bottleneck without changing behaviour.
disable-model-invocation: true
---

# Improve Codebase Performance

Improve performance only where there is a measured problem. Preserve behaviour, public interfaces, accessibility, security, correctness, and readability unless the user explicitly chooses a trade-off.

**This is the skill:** turn "this feels slow" into a tight measurement loop, prove the bottleneck, make the smallest high-leverage change, and show before/after numbers.

When exploring the codebase, use the project's domain glossary if it exists and respect ADRs in the area you're touching. Performance work that ignores domain constraints often optimises the wrong thing.

## Phase 1 - Define the Performance Target

Name the exact thing being improved:

- **Operation** - the route, command, query, render path, build step, test suite, job, or function.
- **Metric** - latency, throughput, memory, CPU, allocations, bundle size, frames dropped, query count, cold start, or build time.
- **Scenario** - input size, dataset, viewport, concurrency, cache state, environment, and flags.
- **Budget** - existing target if one exists; otherwise a concrete "better than baseline by X" target.

If the user gives a vague target, infer a sensible one from the code path and say what you chose. Do not optimise the whole codebase.

## Phase 2 - Build a Measurement Loop

Do not change code until there is a repeatable measurement.

Prefer the fastest loop that exercises the real path:

1. Existing benchmark or perf test.
2. Focused unit/integration benchmark at the public interface.
3. HTTP/CLI harness around the route, command, or job.
4. Browser trace or component profiling for UI rendering.
5. Database `EXPLAIN` / query plan plus representative fixture data.
6. Production-like trace, log sample, flamegraph, HAR, or captured payload replay.
7. Throwaway harness only when no real seam exists.

Make the loop stable:

- Warm caches when the production path is warm; cold-start when that is the problem.
- Run enough iterations to reduce noise.
- Pin random seeds, clock inputs, fixture sizes, and concurrency where possible.
- Record median and tail values when latency matters; average alone hides pain.

If you cannot build a measurement loop, stop and ask for the missing artifact: representative input, dataset, trace, profile, access to the environment, or permission to add temporary instrumentation.

## Phase 3 - Establish Baseline + Guardrails

List every scenario you will report, then measure each at least 3 times before editing. Include one end-to-end measurement of what the user experiences, the Phase 7 shapes that matter here, and any cost that could shift, such as peak memory.

Record the median and the range (lowest to highest run) for each. The range is the noise: a later difference that fits inside it is no change.

If a new scenario comes up later, measure it on the original code too, from a separate worktree or saved copy, so every row in the report has a real "before".

Also lock behaviour:

- Run relevant correctness tests.
- Add or identify a regression test when the optimisation changes logic.
- Record user-visible output for snapshot/diff comparison when tests are thin.
- For UI work, check interaction, layout, accessibility, and loading states.

The baseline should include enough context that another agent could reproduce it: command, environment, commit, dataset, sample size, and measured values.

## Phase 4 - Profile Before Hypothesising

Use profiling to find where time or memory actually goes. Do not start with favourite optimisations.

Only instrument boundaries that distinguish causes. Tag temporary logs/probes with a unique prefix like `[PERF-9f2a]` so cleanup is mechanical.

## Phase 5 - Rank Bottlenecks

Present a short ranked list before changing code:

```
1. <bottleneck>
   Evidence: <profile/baseline result>
   Prediction: If fixed, <metric> should improve by <expected amount/range>.
   Risk: <correctness/readability/operational risk>
```

Pick the top bottleneck unless the user chooses another. Ignore optimisations that are not visible in the profile, unless they remove known algorithmic complexity from the measured path.

## Phase 6 - Optimise One Variable

Make one performance change at a time.

Bad moves:

- Trading correctness for speed without explicit user approval.
- Adding a cache before its invalidation, memory growth and freshness are understood.
- Micro-optimising code outside the measured bottleneck.
- Making interfaces wider or more surprising to hide implementation cost.
- Keeping a faster version that only wins on toy fixtures.

After each change, rerun the measurement loop and the behaviour guardrails, and note its delta for the report. If numbers do not improve, revert your own change or explain why the trade-off is still worth keeping.

## Phase 7 - Verify Under Shape

A performance fix is not done when one happy-path benchmark improves.

Check the shape that matters for the code path:

- Small, normal, and large inputs.
- Cold and warm cache if both exist.
- Low and high concurrency when relevant.
- Empty, sparse, and dense datasets.
- Desktop and mobile viewports for UI work.
- Memory after repeated runs, not just during the first run.

Watch for shifted cost: faster server but slower client, fewer queries but more memory, faster median but worse p95, smaller bundle but delayed interaction.

For a new index, time a representative write before and after. State what the migration locks, including any brief exclusive lock when an online build finishes (MySQL takes one), and make it safe to rerun after a partial failure.

## Phase 8 - Cleanup + Report

Before declaring done:

- [ ] Every baselined scenario rerun on the final code with its original command.
- [ ] Correctness tests/guardrails pass.
- [ ] Temporary `[PERF-...]` probes removed.
- [ ] Throwaway harnesses deleted or clearly marked if intentionally kept.

### Final report

Write it as rendered Markdown, outside any code block, in this order. The figures here are examples:

```markdown
<One sentence: the operation, its headline before and after, and whether the Phase 1 budget was met.>

| What | Before | After | Delta | % | Result |
|---|--:|--:|--:|--:|---|
| **Open the report (end to end)** | 26.0 s | 0.2 s | −25.8 s | −99.2% | Better (130×) |
| Report query, all loans | 3,150 ms | 2,410 ms | −740 ms | −23% | Better |
| Report query, one loan | 41 ms | 42 ms | +1 ms | +2% | No change |
| Peak memory | 348 MB | 377 MB | +29 MB | +8% | Worse |

Median of <n> runs, <environment, dataset and its size, commit>, using `<command>`.

- **Change:** <what was slow and what you did about it>
- **Confidence:** <why the result is trustworthy, what noise remains, what was not tested>
- **Blast radius:** <other callers, readers and writers affected>
- **Risk:** <behaviour, operational or maintainability risk>
```

Fill in the table like this:

- **Rows:** one for every baselined scenario, including those that got worse or did not move. Put the end-to-end row first, in bold, then the parts, then shifted costs such as memory or index writes. Name each row in words the user would recognise.
- **Units:** in every number cell, using the same unit across a row.
- **Delta:** After − Before, always signed.
- **%:** Delta ÷ Before, always signed, worked out from unrounded figures. Use whole numbers, with one decimal place only for changes under 1% and reductions over 99%. Write "n/a" when Before is zero.
- **Result:** Better, Worse or No change. Judge by what is good for that metric, since higher throughput is better and higher latency is worse. Use "No change" when the difference fits inside the noise. Add the multiple when it is 2× or more.
- **Gaps:** write "not measured" in the cell and "n/a" for its delta, % and result, and say why under the table.

When you tried more than one change, add a second table after the bullets with the end-to-end effect of each, including the ones you reverted. Its % is a share of the original baseline, so the rows can be compared:

```markdown
| Change tried | Delta | % | Kept? |
|---|--:|--:|---|
| Skip the unused live calculation | −23.7 s | −91% | Yes |
| Cache the borrower lookup | −0.1 s | −0.4% | No, within noise |
```

If the work reveals that the current module has no good measurement seam, poor locality, or hidden coupling that blocks safe optimisation, say so explicitly and recommend an architectural follow-up.
