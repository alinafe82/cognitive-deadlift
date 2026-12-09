---
name: data-migration-review
description: "Review a planned schema change, backfill, or data move for compatibility, data invariants, safe cutover, and recovery before execution."
---

# Data Migration Review

Preserve judgment about data transitions, not merely whether migration SQL runs.

## Scope

Use before changing persisted data or its interpretation. Use
operational-recovery for an already interrupted migration; use
agent-security-boundary for access changes alone. Skip read-only query tuning
that changes neither data nor its contract.

## Workflow

1. Identify source and target versions, affected records, ownership, deployment
   order, concurrent writers, and the permitted outage or lag. Inspect the actual
   migration and consumers; state missing facts rather than assume a quiet system.
2. Define invariants: stable identities, row counts with explained exclusions,
   nullability, uniqueness, referential integrity, and business totals where
   relevant. Specify how to detect both missing and duplicated records.
3. Build an old/new reader-writer compatibility matrix for every rollout stage.
   Prefer expand, migrate, verify, cut over, then contract. Identify when rollback
   to the old application stops being safe; do not assume a down script restores
   lost data or changed meaning.
4. Review backfill batch bounds, checkpoints, repeat-run behavior, locks, retries,
   and reconciliation of writes arriving during the copy. Estimate resource
   pressure from evidence; propose a bounded rehearsal if volume is unknown.
5. Require a synthetic or authorized isolated rehearsal: forward migration,
   interrupted restart, duplicate execution, old/new compatibility, and invariant
   comparisons. Check backup coverage and observed restore evidence separately
   from backup existence. Keep generated rehearsal artifacts outside the target
   repository and private production records out of fixtures.
6. Define cutover entry criteria, monitoring, abort thresholds, accountable owner,
   and a tested rollback or forward-repair path. Delay destructive contraction
   until compatibility and recovery criteria are met. Classify unsupported safety
   claims as blockers, not successful checks.

## Evidence

Return a review verdict, source/target versions, rollout matrix, invariants and
comparison method, rehearsal commands and observed outcomes, irreversible points,
and owner/abort/recovery criteria. Separate proposed tests from executed proof.
Report unknown volume or restore capability explicitly.

## Boundaries

Review is not authorization to execute a migration, copy private records, alter
production access, or delete old data. Reuse existing authorization for safe local
work; stop before missing consequential approval. Never request raw credentials.
Do not claim restore, compatibility, or zero data loss without observed evidence.

## References

Use [simple](examples/simple.md) and [edge case](examples/edge-case.md) when useful.
[Routing cases](tests/routing.json) support review, not live-agent benchmarking.
