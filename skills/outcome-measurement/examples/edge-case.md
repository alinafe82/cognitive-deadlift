# Sparse Traffic And A Confounded Launch

Input: A small site sees three purchases after a redesign, up from one last week.
A paid campaign began simultaneously. The owner asks whether the redesign worked.

Expected behavior:

- Report the counts without claiming a reliable causal conversion uplift.
- Check eligible visits, attribution windows and duplicate purchase events;
  missing traffic denominators block a conversion-rate claim.
- Separate campaign selection effects from design effects. State that sparse
  before/after data cannot isolate the redesign's contribution.
- Propose an authorized comparison and evidence sufficiency rule before more
  observations; avoid repeated testing until a desired result appears.
- Include refunds, support burden and acquisition cost as relevant guardrails.
- Return inconclusive if evidence remains insufficient, even if build/tests pass.
