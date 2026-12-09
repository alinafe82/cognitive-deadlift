---
name: operational-recovery
description: "Recover a failed or partially completed automation when retries could duplicate side effects, overwrite state, or reuse expired approval."
---

# Operational Recovery

Preserve the ability to distinguish attempted work from confirmed outcomes.

## Scope

Use after a timeout, ambiguous receipt, interrupted state write, or expired
approval in an existing workflow. Skip ordinary failing unit tests with no
external effects; use debugging-lab-notebook instead. Use agent-security-boundary
for a proposed permission change and release-readiness for a planned release.

## Workflow

1. Identify the exact operation, target identity, source version, attempted time,
   persisted intent, observed receipt and outstanding side effects. Read existing
   recovery procedures before making changes.
2. Classify each outcome as confirmed success, confirmed failure before side
   effects, uncertain acceptance, or partial completion. Missing evidence is not
   proof of failure. Prefer read-only receipt reconciliation over a retry.
3. Check evidence timestamps, endpoint/source identity, and approval scope and
   expiry. A fresh lookup of an old receipt does not make the underlying test
   fresh. Never extend an approval or restamp evidence to clear a gate.
4. Choose the smallest authorized recovery. For uncertain sends or accepted
   jobs, verify stable identifiers and original payload evidence; do not blindly
   replay. For partial local writes, inspect the journal and exact backups.
5. Before state changes, take ownership using existing nonblocking locks and
   compare expected prior bytes/version. Back up original state, record intent,
   apply the bounded change, and verify readback. Abort on contention or drift;
   never force-kill an owner or remove an active lock.
6. Verify recovery in the original scope with independent observations where
   required. Preserve unresolved incidents and historical evidence. Describe a
   permanent fix separately from a one-time receipt repair.

## Evidence

Return operation identity, outcome classification, dated evidence, authorization,
recovery performed or blocker, rollback location, and actual verification.
Distinguish transport acceptance, downstream completion and user-visible success.
Record any remaining retry or recurrence risk; do not declare recovery from one
unrelated green check.

## Boundaries

Use redacted or synthetic records. Existing task authorization does not authorize
new spending, wider permissions, expired releases or duplicate external sends.
Do not expose credentials. Keep original timestamps and failed receipts intact.
Stop on missing essential authorization; continue safe read-only investigation.

## References

Read [simple](examples/simple.md) or [edge case](examples/edge-case.md) when useful.
[Routing cases](tests/routing.json) are review fixtures, not behavioral benchmarks.
