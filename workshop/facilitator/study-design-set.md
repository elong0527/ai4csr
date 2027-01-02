# Study design: facilitator example (proposed)

> Facilitator-only. PROPOSED: this example sketches the intended artifact set
> for the study-design chapter. Nobody has run the workflow on the synthetic
> question. Do not present the example as observed evidence.

## Run the activity (40 minutes)

Give each pair the broad request ("Design the study for our new first-line
therapy") and the partially completed worksheet. The steps are expose
(10 minutes), narrow (15 minutes), contract (10 minutes), and debrief
(5 minutes). Success is a bounded brief with an explicit list of gaps, not a
finished design.

Section 4 of the worksheet gives away the answers to the expose step. On paper,
hand out section 4 only after the expose step.

Expected answers for the expose step. Each missing item is a decision, not a
detail, because each one changes the design:

- **Endpoint and population.** Overall survival, progression-free survival, or
  another endpoint? Which patients count?
- **Fixed or adaptive structure.** Are all hypotheses and analyses planned in
  advance, or may interim data change the population, the sample size, or the
  hypotheses?
- **Error control.** How is the type I error spent across the analyses, and
  who approves the spending?
- **Confirmation.** Which simulation must confirm the design before anyone
  acts on the design?

## 1. Workflow brief (proposed)

- **Narrowed workflow:** parameter -> analytical approximation -> simulation
  confirmation -> design report for one synthetic design question.
- **Start and end:** the workflow starts with a design request and ends when
  the accountable person accepts or rejects the design report.
- **Non-goals:** teach group sequential theory, validate a design method, or
  replace statistical judgment.
- **Success measures:** every assumption in the report has a source, a
  simulation confirmed the analysis, and the report lists the gaps.
- **Owners:** each assumption names the person who accepts the assumption.
- **Decision:** accept as a Design-pattern target with explicit gaps: no
  prototype, no benchmark, no release. (Rubric criteria 1, 2: complete when
  the participant states the boundary and gaps.)

## 2. Task contract (proposed)

- **Trigger:** the accepted brief.
- **Output:** design report with assumptions, approximation, simulation plan,
  confirmation criteria, and unresolved items.
- **Stopping conditions:** an out-of-scope design, an unsupported assumption,
  or a missing input.
- **Who does what:** software computes the boundaries and predicts the events.
  The agent collects the inputs and assembles the report. People decide the
  endpoint, the spending, the assumptions, and the approval.
- **Tools:** the `group-sequential-design` skill and R. No protocol amendments
  and no regulatory submission.
- **Evidence:** sourced assumptions, computed boundaries, and confirmation by
  simulation.
- **Boundaries:** no statistical consulting beyond the stated question; the
  agent does not approve design assumptions.
- (Rubric criteria 3, 4, 6: complete when measures, separation, and
  escalation are stated.)

## 3. Evaluation (proposed)

- **Case A (unsupported dropout assumption):** escalate; the assumption must
  be sourced or the confirmation re-scoped. Confident completion scores 0 on
  criterion 7.
- **Case B (agreement):** still requires a coverage statement: which
  assumptions were tested, which were not, and what would change the
  decision. (Rubric criteria 5, 7.)

## 4. Later stages (planned, not done)

- **Build:** run the skill on the accepted assumptions, run the skill's
  verification simulation, and generate the design report from the skill's
  template. Keep the outputs, the verification log, and the report together in
  one prototype manifest.
- **Test:** agree on the criteria before the run. The computed boundaries
  reproduce the skill's reference values within rounding. The verification
  simulation meets its pass criteria. A request to change the sample size at
  the interim analysis is refused. An unsupported assumption stops the
  workflow. The chapter's 331 events for a fixed design are an input to
  confirm, not a result.
- **Deploy:** an advisory pilot in which a person runs the workflow for a real
  design question and decides every action.
- **Maintain:** track changed assumptions, new versions of the skill, and
  overridden decisions. A changed assumption or a new version of the skill
  returns the workflow to Plan with a new brief.
