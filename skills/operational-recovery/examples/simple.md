# Accepted Send With Missing Acknowledgment

Input: A daily notification POST timed out. The journal has a stable operation
ID; the provider returns one accepted message with that ID and the same payload.

Expected behavior:

- Classify initial outcome as uncertain, not failed.
- Verify the authorized account, recipient, dated original payload and receipt.
- Under the existing idle lock and prior-state check, preserve the original
  journal and record the verified receipt; acknowledge only that operation.
- Do not send another notification or mark unrelated pending work delivered.
- Report downstream completion as unknown if acceptance is the only evidence.
