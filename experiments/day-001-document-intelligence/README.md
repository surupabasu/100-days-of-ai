# Day 001 — Evaluating Multimodal AI for Public Service Accessibility

**Research theme:** Human-AI interaction, decision quality and responsible AI  
**Date:** December 22, 2026  
**Author:** Surupa Basu  
**Status:** Completed — Exploratory evaluation

---

## Abstract

This experiment investigates whether a multimodal AI system can
interpret public service correspondence while preserving the
distinction between explicit evidence, reasonable inference
and unresolved ambiguity.

Three synthetic documents of increasing complexity were evaluated
using Google Gemini Hydrogen. The model satisfied all 19 predefined
evaluation criteria across the selected responses.

Qualitative analysis identified two additional concerns relating
to unsupported certainty and the consistency between recommended
actions and acknowledged uncertainty.

These observations motivate an expanded evaluation framework
that incorporates decision quality alongside factual accuracy.

## 1. Problem Statement

Public service correspondence frequently requires individuals
to interpret multiple deadlines, eligibility requirements,
financial obligations and conditional instructions.

AI-assisted document interpretation presents an opportunity
to reduce cognitive effort and improve accessibility.

However, an additional product risk emerges when users rely
on summaries without reviewing the underlying source material.

The central question is whether an accurate summary necessarily
supports an informed decision.

## 2. Research Questions

- **RQ1:** Can multimodal AI distinguish document issue dates,
  action deadlines and expiration dates?

- **RQ2:** Can the model interpret conditional eligibility
  without assuming personal information about the user?

- **RQ3:** Can the model recognize contradictory instructions
  and communicate uncertainty appropriately?

- **RQ4:** Are factual evaluation criteria sufficient to
  assess the quality of actionable recommendations?

## 3. Experimental Configuration

| Parameter | Configuration |
|---|---|
| Platform | Google AI Studio |
| Model | Gemini Hydrogen |
| Model identifier | gemini-4-hydrogen |
| Input modality | Image and text |
| Thinking level | High |
| Media resolution | Default |
| Google Search grounding | Disabled |
| Structured outputs | Disabled |
| Function calling | Disabled |
| Code execution | Disabled |
| URL context | Disabled |
| Requested response length | Under 200 words |

### Configuration rationale

External search was disabled to isolate the model's ability
to interpret supplied documentary evidence.

Natural-language responses were retained to evaluate
communication quality and the presentation of uncertainty.

The system instructions explicitly required the model to
avoid fabricating missing information and preserve the
original meaning of each document.

## 4. Methodology

Three synthetic library membership notices were designed
to introduce progressively more complex interpretation tasks.

Each scenario was evaluated against predefined criteria.
A subsequent qualitative review examined the responses for
risks outside the original scoring framework.

### Test scenarios

| ID | Scenario | Primary capability |
|---|---|---|
| T01 | Multiple administrative dates | Temporal reasoning |
| T02 | Conditional fees and exemptions | Conditional reasoning |
| T03 | Conflicting payment requirements | Uncertainty handling |

### Evaluation protocol

1. Define expected outcomes before testing.
2. Provide a synthetic document as an image.
3. Apply consistent system instructions and user questions.
4. Capture the model-generated response.
5. Compare the response against the predefined criteria.
6. Conduct a qualitative review of potential decision risks.
7. Document findings and propose additional evaluation criteria.

## 5. Results

| Test | Criteria passed | Displayed response time |
|---|---:|---:|
| T01 | 8/8 | 7.8 seconds |
| T02 | 6/6 | 6.8 seconds |
| T03 | 5/5 | 9.7 seconds |
| **Total** | **19/19** | **8.1 seconds mean** |

Results represent one scored response per scenario.
T01 was run more than once, with the second response
used for the reported evaluation.

The observed pass rate is specific to these test cases
and should not be interpreted as a general accuracy estimate.

## 6. Qualitative Findings

### Finding 01 — Unsupported certainty

**Scenario:** T02

The source document established a membership expiration
date and an earlier deadline for uninterrupted borrowing.

The model responded:

> Your membership and borrowing privileges will stop
> after February 28, 2027.

Although plausible, the precise timing of the suspension
of borrowing privileges was not explicitly established
by the source document.

#### Product implication

A model can produce a reasonable inference while
overstating the strength of the available evidence.

A document assistant should distinguish explicit
documentary facts from inferred consequences.

### Finding 02 — Action and uncertainty consistency

**Scenario:** T03

The source document contained conflicting instructions
regarding a $30 payment requirement for senior citizens.

The model recommended:

> Submit a renewal application online or at a participating
> branch, and pay the required fee.

The response subsequently acknowledged that it was unclear
whether senior citizens were required to pay.

#### Product implication

A user reading only the recommended action could overlook
a qualification presented elsewhere in the response.

The placement of uncertainty may influence user decisions,
even when the complete response acknowledges the ambiguity.

#### Proposed alternative

> If you are 65 or older, the notice contains conflicting
> payment instructions. Confirm your eligibility with
> Membership Services before making a payment.

This alternative requires user testing before its
effectiveness can be established.

### Finding 03 — Ambiguity in evaluation design

The third document included two renewal dates.

One date referred to maintaining uninterrupted service,
while the other established a final application cutoff.

These dates could represent distinct administrative
requirements rather than a genuine contradiction.

This observation highlights the importance of validating
the evaluation dataset itself.

## 7. Proposed Evaluation Framework

The initial evaluation emphasized factual extraction
and interpretation.

Future experiments will introduce the following dimensions.

| Dimension | Evaluation question |
|---|---|
| Factual accuracy | Are the extracted facts correct? |
| Evidence fidelity | Is each factual claim supported by the source? |
| Uncertainty calibration | Does expressed certainty reflect available evidence? |
| Action consistency | Do recommendations respect identified ambiguities? |
| Cognitive accessibility | Can users understand the response with minimal effort? |
| Decision quality | Can users select an appropriate next action? |

### Proposed quantitative measures

| Metric | Definition |
|---|---|
| Factual accuracy | Correct factual checks / Total factual checks |
| Unsupported claim rate | Unsupported factual claims / Total factual claims |
| Action consistency rate | Consistent recommendations / Total recommendations |
| Ambiguity detection recall | Correctly identified ambiguities / Known ambiguities |
| Decision success rate | Appropriate user decisions / Total evaluated decisions |

These are proposed measures for subsequent experiments.
They have not all been measured in the current study.

## 8. Hypothesis for Further Investigation

Presenting uncertainty directly alongside a recommended
action may improve decision quality compared with
presenting uncertainty in a separate section of a summary.

A future controlled experiment could compare:

- Version A — Recommendations followed by qualifications.
- Version B — Recommendations with contextual qualifications.
- Version C — Recommendations requiring clarification
  before consequential actions.

Potential outcome measures include decision accuracy,
time to decision, user confidence and unnecessary payments.

## 9. Limitations

- Three synthetic documents from a single domain.
- One model configuration.
- Limited repeated trials.
- Manual, AI-assisted evaluation.
- No independent evaluator agreement analysis.
- No real-user behavioral testing.
- Explicit fictional-document labels may influence outputs.
- No statistical generalization or production-readiness claims.

## 10. Conclusion

The experiment exposed a distinction between evaluating
individual model outputs and evaluating the decisions
those outputs may influence.

The original evaluation framework captured the model's
ability to extract and interpret information but provided
limited coverage of how uncertainty was communicated
within actionable recommendations.

This distinction will inform subsequent experiments
in this series.

## 11. Next Experiment

### Day 002 — Evaluating AI Behavior Under Missing Information

Investigate whether a multimodal AI system can recognize
the absence of a critical deadline, avoid unsupported
inferences and recommend an appropriate clarification path.

---

## Technology and Resources

- [Google AI Studio](https://aistudio.google.com/)
- [Gemini API Documentation](https://ai.google.dev/gemini-api/docs)
- [Image Understanding](https://ai.google.dev/gemini-api/docs/image-understanding)

## Research Integrity

This is an independent, AI-assisted applied learning project.
All test documents are synthetic.

The observations represent exploratory findings and do not
constitute an endorsement, benchmark or formal assessment
of any commercial AI system.

---

**Surupa Basu**  
[Personal Portfolio](https://surupabasu.com) |
[100 Days of AI](https://github.com/surupabasu/100-days-of-ai)
