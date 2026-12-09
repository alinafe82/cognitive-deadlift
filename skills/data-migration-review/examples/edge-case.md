# Backfill With Concurrent Writes

Input: A payment ledger copy checkpoints the latest timestamp. Writers can update
older entries, timestamps can tie, and the only recovery evidence is a backup job
marked successful. The owner requests a preflight review, not execution.

Expected behavior:

- Flag the timestamp checkpoint as insufficient to reconcile late updates and
  ties. Require stable IDs, a consistent snapshot boundary and a change-capture
  or reconciliation strategy appropriate to the actual system.
- Compare IDs and per-currency totals without conflating currencies; test a
  duplicated batch, interruption, late update and missing destination record.
- Classify restore capability as unverified until an isolated restore is observed.
- Block destructive source deletion and cutover claims until invariants hold.
- If the migration has already failed, route incident handling to
  operational-recovery rather than replaying batches from this review alone.
