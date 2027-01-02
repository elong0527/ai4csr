# Study design: participant worksheet (brief + contract + evaluation)

> Complete one coherent set for the study-design workflow. This scenario is
> the anti-example: the starting request is unbounded, and your first job is
> to narrow it into a testable workflow. Maturity for this example is Design
> pattern: the brief and contract are concrete, later artifacts describe the
> proposed implementation and known gaps.

## Activity: frame one design (40 minutes)

Work in pairs with a browser agent or the prepared packet. The goal is a
bounded brief with an explicit list of gaps, not a finished design.

1. **Expose (10 minutes).** List everything that the starting request leaves
   open.
2. **Narrow (15 minutes).** Now read the synthetic question in section 4, and
   complete the brief in section 1 for the synthetic question. Record one
   assumption that needs a human decision.
3. **Contract (10 minutes).** In section 2, name one condition that stops or
   narrows the workflow, and who decides.
4. **Debrief (5 minutes).** Compare your brief with the facilitator example.

Do not read section 4 before the first step is done. The 40 minutes do not
cover section 3.

## 1. Workflow brief (partially completed)

- Artifact version: 0.1 (draft). Status: draft. Date: TODO.

**Unbounded starting request.** "Design the study for our new first-line
therapy." TODO: list what the request leaves open, and explain in one sentence
why the request is not yet a workflow.

**Narrowed workflow (pre-filled).** Turn design parameters into an analytical
approximation, confirm by simulation, and report the design decision:
parameter -> approximation -> simulation confirmation -> design report.

**Current process and trigger event.** TODO.

**Minimum valuable workflow and non-goals.** One synthetic design question
with stated assumptions and planned confirmation criteria. Non-goals: TODO
(hint: this chapter is not a statistics textbook).

**Biometrics decision required.** TODO: accept, revise, or stop?

## 2. Task contract (partially completed)

- Artifact version: 0.1 (draft). Status: draft. Workflow brief version: TODO.

**Objective.** TODO: state what the workflow produces for the synthetic
design question.

**Scope and stopping conditions.** TODO: name one scope boundary and one
condition that stops the workflow for human input.

**Deterministic rules vs model tasks.** TODO: which parts are exact
computation, and which need judgment?

**Human review points.** TODO: who approves the design assumptions?

## 3. Evaluation (two required cases)

**Case A (missing context).** The simulation confirmation assumes a dropout
rate that no source supports. TODO: write your disposition.

**Case B (no finding, coverage required).** The approximation and simulation
agree. TODO: state what coverage you still require before accepting.

**Biometrics decision required.** TODO: accept, revise, or reject with
reasons.

## 4. Synthetic question (read after the Expose step)

Prepare a group sequential design for a two-arm Phase 3 trial with
progression-free survival (PFS) as the primary endpoint, one interim analysis,
and one final analysis. The accepted assumptions are invented for teaching:

| Design element | Accepted assumption |
|---|---|
| Patients | One population, intention to treat |
| Hypothesis | Superiority, one-sided alpha 0.025 |
| Randomization | 1:1 |
| Effect and power | Hazard ratio 0.70, 90% power |
| Alpha spending | Lan-DeMets, O'Brien-Fleming type |
