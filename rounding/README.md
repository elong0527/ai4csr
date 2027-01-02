# Rounding review skill

This folder holds a one-file agent skill that checks R code against one rounding
rule, and the notes behind the skill. The notes left the
[book](https://ai4csr.org/) in January 2027. The book now explains only why a
rounding rule must be written down:
[Rounding: why agents disagree](https://ai4csr.org/12-workflow-rounding.html).

| File | What the file holds |
|---|---|
| [`SKILL.md`](SKILL.md) | The skill: instructions for reviewing R code against rule BR-001 |
| [`exploratory-review.md`](exploratory-review.md) | The three rounding rules, the scope of BR-001, and a first open prompt with its limits |
| [`design.md`](design.md) | How the skill was designed through the six stages of the AI-first SDLC |
| [`lab.md`](lab.md) | A hands-on lab: run the skill on a synthetic R example and check the response |

To try the skill, start with the lab. To install the skill, copy only
`SKILL.md`. To test an agent, keep `lab.md` out of the agent's reach, because
the lab contains the answer key.
