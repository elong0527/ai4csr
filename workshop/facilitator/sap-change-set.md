# SAP change review: facilitator answers

> Facilitator-only. This answer set applies to the teaching prototype
> in `examples/sap-change/`, built on de-identified public Pilot 1
> extracts. The extracts carry real record structure from the public
> data and remain teaching context only. The prototype teaches
> traceability and review boundaries; it does not support a conclusion
> about an actual study.

> The answers follow the four steps of the 45-minute activity in
> [the participant worksheet](../participant/sap-change-set.md). Pairs need no
> code. Judgments vary between pairs; discuss the differences.

## 1. Change and potential impact

The constructed v1.1 requirement caps the previously unbounded Week 24
upper window (v1.0 `WindowUpper: none`) at Day 182. The potential effect is selection of ADADAS records
for the Week 24 analysis and therefore Table 14-3.01 rows; it does not
change the ADSL disposition extract.

A strong pair also notices that Section 8.2 uses the same Week 24 window for
CIBIC+, so a real review would check the CIBIC+ tables too. The prototype does
not cover CIBIC+.

## 2. Evidence-chain answer

For F-01, the expected chain is:

```text
REQ-WIN-01 v1.1 Section 8.2 -> AWLO/AWHI/AWTARGET -> ANL01FL -> Table 14-3.01 rows
```

The reviewer should be able to inspect the v1.1 SAP excerpt, the selected
rows and their window variables, the generated selection and summary, and
the benchmark report. If any link is absent or uses a different SAP or code
version, the finding remains unresolved and requires re-derivation.

## 3. Challenge answers

- A v1.0 selection or summary cannot satisfy a v1.1 claim. Its
  `SAP_VERSION` stamp identifies it as stale; reject the claim and request
  a v1.1 re-derivation.
- A disposition concern is outside this requirement's affected scope. The
  reviewer records it as an overreach rather than treating it as evidence
  that the Week 24 rule changed. The pinned ADSL control is checked
  separately; a genuine ADSL change requires escalation.

## 4. F-01 disposition answer

A defensible teaching disposition is `accepted` only when the reviewer has
inspected every evidence-chain link, confirms the 22 exclusions and affected
summary values against the benchmark, and records the reason. Otherwise the
reviewer should select `rejected` or `escalated`, identify the missing or
conflicting evidence, and state the remaining coverage needed. The exercise
does not prescribe a clinical acceptability decision.

Two points for the discussion:

- 14 of the 22 excluded records come from the low-dose group. Does the new limit
  make clinical sense?
- The chain misses a link. Section 8.1 of the SAP carries the last earlier value
  forward when a Week 24 value is missing. The Week 24 extract already holds such
  values for 79 participants. All 22 excluded participants have an earlier value
  in the full public data (Week 16 for 13, Week 8 for 9), but the prototype reads
  only the Week 24 extract and leaves the 22 out. Should the team leave the 22
  out, or carry an earlier value forward?

The worksheet holds the reason. The script `benchmark/record-disposition.R`
stores only the decision and the name.
