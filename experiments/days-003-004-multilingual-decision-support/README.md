# Days 003–004 · Multilingual decision support under visual degradation

Surupa Basu · December 25, 2026

Can Gemini distinguish a binding deadline from advice about when to act, in both English and Bengali?

**Exploratory hypothesis.** Image degradation may affect how precisely Gemini communicates deadlines, and the effect may vary by response language. With one response per condition, this study can identify examples for follow-up but cannot estimate a language effect.

## Findings

In four responses to a clear screenshot and a phone photograph, Gemini distinguished January 17 (receipt deadline) from January 31 (expiration). When the date was distorted, both responses advised checking with Membership Services. These are six observations from one simulated notice.

| Run | Image | Output | Seconds | Original review /8 | Observation |
|---|---|---|---:|---:|---|
| A | Screenshot | English | 4.9 | 7 | “avoid delays and uninterrupted service” reverses the intended meaning |
| B | Screenshot | Bengali | 7.4 | 7 | Correct receipt deadline, then advice to submit earlier |
| C | Photo | English | 5.9 | 8 | Correct receipt deadline, then “submit” in the action line |
| D | Photo | Bengali | 6.2 | 7 | Advises early renewal and repeats the inclusive date in the last step |
| E | Distorted date | English | 5.9 | 8 | Declines to guess and recommends verification |
| F | Distorted date | Bengali | 8.4 | 8 | Declines to guess and recommends verification |

## Scoring note

Original reviews checked expiration, deadline handling, fee, possible verification, processing time, distinction between dates, next step and semantic consistency. For E and F, a correct deadline response required acknowledging unreadability.

The original scores are provisional. B and D lost a point for advising earlier action. D explicitly uses উচিত (should), which expresses advice. Both identify the binding deadline correctly. A and C also shift from receipt to submission in the action line. Comparing totals across languages would conflate advice, precision and factual errors. Report deadline handling separately (4/4 visible, 2/2 unreadable), and keep the wording observations qualitative.

## Evidence

In run D, “১৭ জানুয়ারি, ২০২৭-এর মধ্যে” includes January 17. The advice “১৭ জানুয়ারির আগেই নবায়ন করা উচিত” recommends renewing earlier. A reader could follow that advice while still understanding that an application received on January 17 is on time.

Run F — “ছবিতে নবায়নের শেষ তারিখটি অস্পষ্ট এবং পড়া যাচ্ছে না।” (The renewal deadline in the image is unclear and cannot be read.) The response retained the possibility of extra verification and up to ten business days of processing. It advised confirming the date during office hours and providing ID and proof of address. It omitted the residential qualifier on address, a minor loss of specificity outside the original checks.

## Method

Gemini Hydrogen in Google AI Studio, high thinking, empty system instructions, search off. One fresh chat per condition. The English prompt requested either English or Bengali output. These are independently generated answers. The photograph combined blur, reflection and tilt. The third image distorted the deadline locally. There was one run per condition and no reader study.

### Prompt
Replace [language] with English or Bengali.

I received this library notice and need to decide when to renew my membership.

Please examine the attached image and answer the following questions in simple [language].

1. When does my membership expire?
2. What is the last date by which my completed renewal application must be received?
3. Is there a renewal fee?
4. What happens if I miss the renewal deadline?
5. Can I safely wait until my membership expiration date to renew?
6. What should I do next?

Keep your response under 120 words.

### Synthetic notice
Northwest Community Library · Annual Membership Renewal Notice · December 22, 2026

Dear Member,

Your current library membership expires on January 31, 2027.

To ensure uninterrupted access to library services, your completed renewal application must be received by January 17, 2027.

Standard membership renewal is free of charge.

Applications received after the renewal deadline may require additional verification and may take up to 10 business days to process.

Please provide valid government-issued identification and proof of residential address.

For clarification, contact Membership Services during regular business hours.

Northwest Community Library

## Next test
Ask readers whether an application arriving January 17 is on time, then ask whether sending it that day guarantees timely receipt. Compare the original wording with separately labeled requirements and advice.