---
name: outcome-measurement
description: "Define evidence that a proposed product or engineering change improves an outcome, with a baseline, guardrails, and a decision rule before optimizing."
---

# Outcome Measurement

Preserve the ability to tell useful improvement from a better-looking number.

## Scope

Use when choosing success criteria for a change or evaluating whether an observed
metric supports keeping it. Use evidence-to-test for a known regression invariant,
and assumption-audit for assumptions outside measurement design. Skip implementing
an already specified assertion or merely displaying an existing metric.

## Workflow

1. Name the affected user, desired outcome, decision to make, and proposed causal
   mechanism. Separate user benefit from proxies such as clicks or code volume.
2. Define the primary metric operationally: event, numerator/denominator if
   applicable, unit of analysis, eligible population, exclusions, and observation
   window. Check event loss, duplicates, clock boundaries and attribution before
   interpreting changes. Missing observations are not zero outcomes.
3. Establish a dated, comparable baseline with source/version and known gaps.
   Identify selection bias, seasonality and concurrent changes. Choose a feasible
   comparison: controlled rollout when authorized, otherwise a bounded before/after
   observation with explicit causal limits. Never invent baseline values.
4. Specify guardrails and countermetrics for harm or gaming: errors, latency,
   accessibility, abandonment, cost or support burden as relevant. Check affected
   subgroups without exposing private data or relying on tiny cohorts.
5. Before observing the result, define a useful improvement threshold, observation
   duration or evidence sufficiency rule, harm/stop condition and decision owner.
   Account for uncertainty, repeated peeking and multiple comparisons; do not
   manufacture significance or choose a threshold after seeing the outcome.
6. Validate instrumentation with synthetic events, including duplicates and missing
   data. Compare actual outcomes with the original rule. Report keep, revise,
   revert, or inconclusive, with uncertainty and alternative explanations. A green
   build does not prove product benefit; insufficient traffic remains inconclusive.

## Evidence

Return outcome and hypothesis, metric definition, dated baseline or gap,
comparison design, guardrails, predeclared decision rule, instrumentation checks,
and observed result versus proposed work. State what would falsify the claim.
Keep generated measurement reports and evaluation artifacts outside the target
repository; distinguish association from supported causality.

## Boundaries

Do not add trackers, send telemetry, expose customer records, run production
experiments, or spend money without applicable authorization and privacy review.
Use synthetic or approved aggregate data. Do not generate artificial engagement,
promise revenue, or treat a proxy improvement as success when guardrails fail.

## References

Use [simple](examples/simple.md) and [edge case](examples/edge-case.md) when useful.
[Routing cases](tests/routing.json) support review, not live-agent benchmarking.
