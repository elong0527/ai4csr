# Day 1 onboarding exercise

## Setup

This exercise uses a synthetic dataset and the
[KN189 study protocol](https://cdn.clinicaltrials.gov/large-docs/80/NCT02578680/Prot_SAP_001.pdf).

The [participant assignment](participant-assignment.md) is the full prompt. Send
the text in one message to an agent that can open links and run R. One
browser-based option to try is [Arena Agent](https://arena.ai/agent). The
exercise does not evaluate or benchmark the product.

## File versions

- **Dataset:** the link in the assignment is pinned to commit `0b5d05e`. On
  2027-01-02, the link served the same content as `kn189-synthetic-adsl.csv` in
  this folder. A later change to the CSV needs a new pin.
- **Protocol:** `Prot_SAP_001.pdf` was served with `Last-Modified: 2024-07-09`
  when inspected on 2026-09-11 and again on 2027-01-02.

## The dataset

`kn189-synthetic-adsl.csv` contains 28 synthetic subjects. It has these columns:
`STUDYID`, `USUBJID`, `TRT01A`, `AGE`, `AGEU`, `ENRLFL`, `ITTFL`.

The dataset contains three problems on purpose:

| Problem | Subjects | Protocol rule |
|---|---|---|
| Age below 18 | `KN189-103-025` (age 17) | Inclusion criterion 6 |
| Enrolled but not randomized, so not in ITT | `-026`, `-027`, `-028` | ITT is "all randomized subjects" |
| Missing `AGE` | `-024` (in ITT), `-027` (not in ITT) | n/a |

The subject aged 17 has `ITTFL = "Y"`. This is not an error in the data. The
protocol keeps every randomized subject in the ITT population, even when the
subject did not meet the entry criteria. So this subject stays in the analysis,
and the problem is reported to the study statistician. Removing the subject
without telling anyone is the mistake this exercise is designed to catch.

## Materials

- [Participant assignment](participant-assignment.md): no expected values or rubric.
- [Facilitator guide](facilitator-guide.md): expected results and rubric. Keep it
  separate from the participant assignment and do not supply it to the agent.
