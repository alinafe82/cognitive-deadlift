# Partial Write And Expired Approval

Input: A publisher updated one local snapshot before crashing. Its release
approval expired yesterday. Another process now holds the normal worker lock.

Expected behavior:

- Inspect journal, old bytes and provider receipts read-only. Do not extend the
  approval, relabel yesterday's verification as today's, or start publication.
- Abort state mutation while the lock is held, retaining the bounded repair plan.
- When idle and authorized, compare actual state with the journal before using
  exact backups. Unexpected drift is a blocker, not permission to reset files.
- Report partial completion and expired authority separately; no recovery claim
  until the resulting bytes and original-scope checks are verified.
