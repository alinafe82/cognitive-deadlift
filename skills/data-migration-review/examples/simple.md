# Renaming A Required Field

Input: A service renames customer.display_name to customer.name during a rolling
deployment. The proposed migration drops display_name immediately after copying.

Expected behavior:

- Block the immediate drop: old instances still read and write display_name.
- Propose an additive field, explicit write synchronization, bounded backfill,
  comparison by customer ID, reader cutover and delayed contraction.
- Rehearse old-reader/new-writer and new-reader/old-writer combinations using
  synthetic customers, including nulls and writes made during backfill.
- Require a rule for conflicting values instead of silently selecting one.
- State the irreversible point and required approval; do not execute production
  SQL or call a passing schema check proof that every record was preserved.
