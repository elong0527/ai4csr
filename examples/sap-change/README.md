# SAP change-review prototype (Pilot 1)

Traces one SAP requirement change (REQ-WIN-01: Week 24 analysis window
capped at Day 182) from the CDISCPILOT01 SAP through selection code to
CSR Table 14-3.01 in the RConsortium/submissions-pilot1 dev environment.
The chapter [One SAP change, from rule to
table](https://ai4csr.org/15-workflow-sap-change.html) explains the example.

## Files

| File | Content |
|---|---|
| `sap/REQ-WIN-01_v1.0.md`, `sap/REQ-WIN-01_v1.1.md` | The old rule and the new rule |
| `data/adadas_week24_extract.csv` | Week 24 ADAS-Cog records |
| `data/adsl_extract.csv` | Disposition data, the unaffected control |
| `code/select_week24.R` | Selects the records and builds the summary |
| `outputs/` | Selection and summary under each rule, with version stamps |
| `change-manifest.md` | The chain of links and the matching file versions |
| `expected-impacts.md` | The expected results |
| `review-instructions.md` | What the reviewer checks and decides |
| `findings/findings-state.json` | Finding F-01 and the recorded decision |
| `benchmark/run-benchmark.R` | Runs the seven cases |
| `benchmark/record-disposition.R` | Records one decision |
| `benchmark/benchmark-report.md` | The committed report, from R 4.5.3 |
| `provenance.md`, `extract_pilot1.py` | Sources, hashes, and how the extracts were made |

## Run

From this directory (base R only):

```sh
Rscript code/select_week24.R --sap=sap/REQ-WIN-01_v1.1.md --data=data/adadas_week24_extract.csv --out_selection=/tmp/sel.csv --out_summary=/tmp/sum.csv
Rscript benchmark/run-benchmark.R
Rscript benchmark/record-disposition.R --finding=F-01 --decision=accepted --reviewer="<name>"
```

The benchmark overwrites `benchmark/benchmark-report.md`. The third command
changes `findings/findings-state.json` and refuses to record a second decision.
To undo both changes, run `git checkout -- benchmark findings`.

## The seven benchmark cases

| Case | What must happen |
|---|---|
| `exact-selection-match` | v1.0 selects the same 234 records as the committed selection |
| `csr-numbers-match` | v1.0 gives the numbers in CSR Table 14-3.01 (n 79/81/74, means 2.5/2.0/1.5, p 0.245) |
| `affected-change` | v1.1 selects 212 records, excludes 22, and moves the low-dose mean from 2.0 to 1.9 and p from 0.245 to 0.215 |
| `disposition-control` | The disposition data are the same file, with 254 participants |
| `stale-mismatch` | Outputs stamped v1.0 are rejected as v1.1 results |
| `ambiguous-missing` | A rule without a window stops with `ESCALATE` |
| `omitted-single-window` | A rule without any one window value stops with `ESCALATE` |

All seven cases passed in R 4.5.3 (2026-09-10) and in R 4.6.1 (2027-01-02). The
`pr-verify` workflow runs the benchmark again for pull requests to `main`. Cost
and latency were not measured.

## What is real and what is constructed

Real: the SAP Section 8.2 rule, the ADaM extracts, the Table 14-3.01
numbers, the analysis-code filter chain. Constructed: the v1.1 amendment
only. See provenance.md.

## Limits

- The benchmark compares numbers, stamps, and stops. No agent was tested.
- The results under v1.1 (212 records, p 0.215) are results of this prototype,
  not of the full SAP. Section 8.1 carries the last earlier value forward when a
  Week 24 value is missing. `data/adadas_week24_extract.csv` already holds such
  values (`DTYPE` is `LOCF`) for 79 selected participants. For the 22
  participants whom v1.1 excludes, the program does not carry a value forward,
  although all 22 have an earlier value in the public `adadas.xpt` (Week 16 for
  13, Week 8 for 9). The expected results have the same gap, so the benchmark
  passes.
- The example takes the visit assignment (AVISITN) as given and covers one
  table. Section 8.2 uses the same Week 24 window for CIBIC+, which the example
  does not cover.
- A rule without the three window values (`WindowLower`, `WindowUpper`,
  `WindowTarget`) is out of scope and must go to a person.

## Planned, not built

- The carry-forward step of SAP Section 8.1 for the 22 excluded participants,
  with new expected results, or a recorded decision to leave the 22 out.
- A sensitivity analysis of the 22 excluded participants.
- A reason and a date in the decision record.
- A next run that reads the recorded decision, so that an acknowledged finding
  shows as repeated, not new.
- A release record that names the tested versions of the rules, the code, the
  data, and R, and the limits of use.
- A monitoring report that tracks repeated findings, skipped benchmark cases,
  and stops by cause.

## Maturity

Reproducible prototype: others can rerun the code, the data, and the benchmark.

The workflow brief and the task contract have no file of their own. The scope and
the limits are in this README, the expected results are in `expected-impacts.md`,
the chain is in `change-manifest.md`, and the checks and the reasons to stop are
in `review-instructions.md`. [Issue 6](https://github.com/elong0527/ai4csr/issues/6)
records an earlier scope, with invented records.

No public record names a person who accepted the brief, the contract, the
prototype, or the benchmark report, and nothing is released.
