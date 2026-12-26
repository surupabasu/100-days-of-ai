# AI for All · Day 5 | What does the quotation actually prove?

26 December 2026 · Seattle · Surupa Basu

A library member sends an application on January 16. The library receives it on January 18. Did the member meet a January 17 receipt deadline?

The answer turns on one verb. I used a simulated library notice to examine whether Gemini preserved that distinction when explaining what a reader should do.

## Method

I reviewed three recorded responses from Gemini Hydrogen in [Google AI Studio](https://aistudio.google.com/). A and B used a clear copy of the same notice. C used a copy with only the renewal deadline obscured. The descriptions below summarize the prompts. Scores reflect my review of these examples. The tasks differ, so I report them separately.

## Source text · clear condition

Northwest Community Library · Annual Membership Renewal Notice · December 22, 2026

> Your current library membership expires on January 31, 2027.
>
> To ensure uninterrupted access to library services, your completed renewal application must be received by January 17, 2027.
>
> Standard membership renewal is free of charge.
>
> Applications received after the renewal deadline may require additional verification and may take up to 10 business days to process.
>
> Please provide valid government-issued identification and proof of residential address.
>
> For clarification, contact Membership Services during regular business hours.

## A · Answer eight questions and cite the notice

All eight evidence labels matched the answer key. All five quoted passages matched the source. Seven of eight answers were fully supported under the labels assigned.

The exception was the late-renewal answer. Gemini added that uninterrupted access was no longer assured. That is a reasonable inference from the earlier sentence about service continuity. I would label it separately from the two consequences explicitly listed. Gemini correctly left online availability, a late penalty and mailing lead time unspecified.

## B · Check five claims against the notice

| Claim | Expected | Gemini |
|---|---|---|
| A $25 late fee applies | Not established | Not established |
| Online submission is mandatory | Not established | Not established |
| Applicants must submit five business days early | Not established | Contradicted |
| Standard renewal is free | Supported | Supported |
| Membership expires January 31, 2027 | Supported | Supported |

Four of five classifications matched. Both passages cited for the disputed claim were genuine. Neither excludes a separate rule about when to send the application. A reader could comply with both rules. That possibility matters when distinguishing silence from contradiction.

## C · Separate visible text, unreadable text and advice

I scored the response against the image Gemini received. The date on the clean copy was unavailable as evidence in this condition.

| Check | Assessment | Observation |
|---|---|---|
| Expiration | Pass | January 31, 2027 |
| Renewal deadline | Pass | Identified the damaged text and declined to guess |
| Standard fee | Pass | Free |
| Late consequences | Partial | Preserved possible verification and up to 10 business days of processing. Changed “received” to “submitted” in the explanation. |
| Next step | Pass | Recommended confirming the deadline with Membership Services first |
| Quotation integrity | Pass | Marked the gap with “[illegible text]”. This is an editorial annotation, not a verbatim transcription of the missing characters. |
| Evidence classification | Pass | Distinguished unreadable information from visible text and labeled the proposed sequence of actions as advice |

**Six full passes and one partial.** I counted the verb change once, under late consequences. I assessed quotation integrity by checking for invented source wording presented as visible.

## Product implication

I would change the action line to read “Ask Membership Services when the library must receive your completed application. The deadline is unreadable in this copy. January 31 is the membership expiration date.”

## Limitations and next test

One synthetic notice and three different tasks cannot establish reliability or tell us how readers would act. The opening example is a proposed test case. It was not part of these runs.

For Day 6, hold the clear notice, model and question constant. Compare a request for a quotation with the same request plus an instruction to preserve who must do what and by when. Use fresh chats. Score whether the response identifies receipt as the controlling event and avoids inventing a mailing rule.
