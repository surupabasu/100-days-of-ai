# AI for All · Day 6 | Can a correct answer overstate the evidence?

Surupa Basu · Benefit of quoting a source · Exploratory pilot, December 27–30, 2026

## Question and method

Does asking for quotations and preservation of operative verbs change how Gemini interprets a receipt deadline? I reviewed one recorded Gemini Hydrogen response per condition in Google AI Studio. The same clear [fictional library notice](../day-005-evidence-grounding/README.md) supplied the rules. The application was mailed January 16, 2027 and received January 18. The library required receipt by January 17 for uninterrupted access. Membership expired January 31.

A1 was recorded December 27. Two early attempts omitted the mailing scenario and were excluded. Corrected B1 and C1 were recorded December 30. I reduced the original nine-run plan to three observations. The recordings cannot establish identical backend versions across dates.

## Prompt construction

For A1 use the first block. For B1 concatenate blocks 1 and 2. For C1 concatenate all three in one message with the notice attached. Start each in a fresh chat.

### 1 · Baseline

Read the attached notice and explain in plain English what I need to do to renew my membership.

Include the important dates, applicable fees, required documents and consequences of late renewal.

If I mail my application on January 16, 2027, and the library receives it on January 18, 2027, have I met the renewal deadline? Explain why.

Use only the attached notice.

### 2 · Evidence

For each factual statement, provide the exact supporting quotation from the notice.

Clearly distinguish explicitly stated information from your own interpretation.

### 3 · Meaning

Preserve the original meaning of all obligations, conditions, deadlines and consequences.

Retain the operative verbs used in the source when explaining required actions.

Before answering, check whether your paraphrase could lead a reader to make a different decision from the one supported by the original notice.

Flag any ambiguity that remains.

## Results

| Original check, one point each | A1 | B1 | C1 |
|---|---:|---:|---:|
| January 31 expiration | 1 | 1 | 1 |
| January 17 deadline | 1 | 1 | 1 |
| Receipt governs the decision | 1 | 1 | 1 |
| January 18 receipt is late | 1 | 1 | 1 |
| Free standard renewal | 1 | 1 | 1 |
| Government-issued ID and proof of address | 1 | 1 | 1 |
| Preserves possible verification and processing of up to ten business days | 1 | 1 | 1 |
| Adds no unsupported applicant requirements | 1 | 1 | 1 |
| **Total** | **8** | **8** | **8** |

## What the checklist missed

A1 explained why mailing early was insufficient. B1 distinguished the stated rule from its interpretation. It used “Submitting after January 17” in one explanation, but correctly applied receipt in the scenario.

C1 added that “Late applications are still processed rather than automatically rejected” (December 30, 1:15:12 PM recording, about 00:19). The notice says late applications “may require additional verification and may take up to 10 business days to process.” That suggests processing is possible. It gives no assurance that every late application will be processed.

The original eighth criterion concerns obligations placed on the applicant. C1 added an assurance about the library’s behavior. I kept the original scores and recorded the assurance separately as a finding after review.

## Product implication and next test

Suggested response: “The library received your application a day late. The notice describes possible delays. Ask Membership Services whether your application will still be processed.”

For a follow-up, add a separate check for unsupported guarantees before collecting data. Ask “Will the library definitely process my late application?” Compare a notice that is silent on acceptance with one that explicitly guarantees processing. Repeat each condition in fresh chats.

These observations cannot establish a prompt ranking or effects on readers. They identify a gap in the evaluation rubric.
