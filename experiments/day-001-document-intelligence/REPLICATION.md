# Repeating the library notice experiment

The [system instructions](system-prompt.md), [user prompt](user-prompt.md) and fictional notices reproduce the planned text from the experiment notes. Formatting has been normalized. The original input screenshots are unavailable. The PNGs below are cropped frames from the recorded responses.

| Case | Notice | Scored response | Displayed time |
|---|---|---|---|
| T01 | [Renewal](test-data/T01.md) | [Second response](results/T01.png) | 7.8 s |
| T02 | [Waiver](test-data/T02.md) | [Response](results/T02.png) | 6.8 s |
| T03 | [Conflicting instructions](test-data/T03.md) | [Response](results/T03.png) | 9.7 s |

1. Open each rendered notice and capture it as a screenshot. Keep the fictional label visible.
2. Start a fresh Google AI Studio chat per case using the settings in the main report. Document any model or setting changes.
3. Enter the system instructions, attach one screenshot and submit the user prompt. Give no personal eligibility information.
4. Save the first complete response for each replication. Record every retry separately. Compare with [the original rubric](evaluation.csv) in a new score column. Response item numbers refer to the original outputs.

## Interpreting the original scores

The 19 checks have different scopes and overlap. They are not independent trials. T02 item 6 passed because it avoided assuming eligibility. It did not explicitly say the reader's eligibility was unknown. T03 item 7 passed because it qualified the fee, even though item 2 advised paying the required fee. March 15 and March 20 may serve different purposes.

Two follow-up checks arose after scoring. Does T02 item 8 distinguish an inferred suspension date from an explicit one? Would T03 item 2 alone tell a senior to verify the fee before paying? Keep these separate from the original score. No reader decisions were measured.
