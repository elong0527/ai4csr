# SAP change review: participant worksheet (brief + contract + evaluation)

> Complete one coherent set for the SAP change-review workflow. One accepted
> requirement change must be traced through SAP, code, and results, including
> coverage and unresolved decisions.

Start with the 45-minute activity. Sections 1 to 3 then plan, specify, and test
a workflow for the same change.

## Activity: trace one change in 45 minutes

Work in pairs, with no coding. One person is the reviewer, and the other person
challenges the evidence. All files are in
[`examples/sap-change/`](../../examples/sap-change/). The v1.1 rule is invented
for teaching and is not part of the real SAP.

1. **Read the change (10 minutes).** Open
   [`sap/REQ-WIN-01_v1.0.md`](../../examples/sap-change/sap/REQ-WIN-01_v1.0.md)
   and
   [`sap/REQ-WIN-01_v1.1.md`](../../examples/sap-change/sap/REQ-WIN-01_v1.1.md).
   State in one sentence what changed, and name the table rows that the change
   could affect.
2. **Check the chain (15 minutes).** Find finding F-01 in
   [`findings/findings-state.json`](../../examples/sap-change/findings/findings-state.json).
   Follow each link of the chain back to a file. Write down anything that you
   cannot inspect.
3. **Challenge the review (10 minutes).** First, present
   [`outputs/selection_v1.0.csv`](../../examples/sap-change/outputs/selection_v1.0.csv)
   as the result under v1.1. Then claim that the disposition data must have
   changed too. The reviewer answers both challenges and cites
   [`review-instructions.md`](../../examples/sap-change/review-instructions.md).
4. **Record a decision (10 minutes).** Complete the decision record below.

### Decision record for finding F-01

- Decision: TODO: accept, reject, or escalate.
- Reason: TODO: cite the evidence for each link that you checked.
- Coverage still required: TODO: name what you did not or could not check.
- Decided by, and date: TODO.

## 1. Workflow brief (partially completed)

- Artifact version: 0.1 (draft). Status: draft. Date: TODO.

**Problem and people affected.** TODO: who is affected when an SAP change
does not reach the code or results?

**Current process and trigger event.** TODO: name the event that starts this
review.

**Minimum valuable workflow and non-goals.** Follow one accepted SAP change
through code and results; detect stale or missing context; record an
accountable disposition. Non-goals: TODO.

**Biometrics decision required.** TODO: accept, revise, or stop?

## 2. Task contract (partially completed)

- Artifact version: 0.1 (draft). Status: draft. Workflow brief version: TODO.

**Objective.** TODO: state what the review produces for one SAP change.

**Scope and stopping conditions.** TODO: name one boundary and one stop
condition (hint: ambiguous change language).

**Evidence and coverage.** TODO: what must a finding cite, and what does the
coverage statement include?

**Human review points.** TODO: who records the final disposition?

## 3. Evaluation (two required cases)

**Case A (missing context).** The SAP change references an analysis
population whose definition is ambiguous. TODO: write your disposition.

**Case B (no finding, coverage required).** Code and results already reflect
the change. TODO: state the coverage you still require.

**Biometrics decision required.** TODO: accept, revise, or reject with
reasons.
