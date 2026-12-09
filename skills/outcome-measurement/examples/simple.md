# Fewer Clicks Is Not Necessarily Better

Input: A team proposes removing a confirmation step because it should reduce
clicks. They have no reliable baseline of successful submissions.

Expected behavior:

- Name the outcome: users complete a correct submission, not simply fewer clicks.
- Define successful submissions per eligible attempt and a consistent window;
  deduplicate retries by attempt ID, not by customer identity alone.
- Use accidental submissions, reversals, errors and accessibility as guardrails.
- Validate synthetic success, retry and missing-event cases before comparing.
- Record the baseline gap and a predeclared decision rule with the owner. Do not
  invent a success uplift or deploy a new tracker without authorization.
