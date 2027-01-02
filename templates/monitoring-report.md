# Monitoring report: <short title>

> Mark the record SIMULATED when it exercises the format without operating
> history. A classroom exercise does not create production release approval or
> operating history.

- Artifact version: 0.1 (draft)
- Status: simulated | active | superseded
- Workflow: <same name as the workflow brief>
- Release record version: <version of the authorized release>
- Authors: <Biometrics owner; AI engineer>
- Reporting period: <dates or "simulated exercise">
- Date: <YYYY-MM-DD>

## Biometrics decision required

<The decision this report asks for: continue, change, restrict, or retire the
workflow.>

## Run volume, completion, and failures

<Trends over the reporting period; real numbers or clearly labelled simulated
numbers.>

## Quality against benchmark expectations

<Quality measures compared with the accepted benchmark; drifts and surprises.>

## Findings, overrides, and escalations

<False positives, missed findings, human overrides, escalations, and coverage
gaps. Changes in inputs, rules, tools, or models since the last report.>

## Review economics and reviewer calibration

<Operating review design. Sampling rates by finding class: deep review vs
spot check, and the basis for the split. Review cost: review time per finding
class compared against the cost of doing the work directly, and the
conditions under which the gate pays for itself. Calibration signals:
override rate, inter-reviewer agreement on shared samples, and trend
indicators of rubber-stamping decay, such as falling variance in review
outcomes or declining override rates without improvement in upstream
quality. Report the calibration metric even when it looks healthy.>

## Incidents and corrective actions

<Incidents, root causes, corrective actions, and unresolved risks.>

## Feedback and proposed changes

<User feedback and proposed rule, instruction, test, or workflow changes. Rule
and policy changes require human approval before becoming active.>

## Engineering contribution

<Availability, errors, latency, cost, version drift, and technical signals.>

## Evidence attached

<Dashboards, logs, or snapshots; state coverage and gaps.>

## Accountable human gate

- Gate: continue, change, restrict, or retire the workflow.
- Owner: <named role>
- Decision: <pending | continue | change | restrict | retire> on <date>

## Next-stage event

<An accepted improvement or a breached control band creates a new workflow
brief and returns the lifecycle to Plan.>
