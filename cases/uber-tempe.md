# Uber in Tempe · How much time did the operator have?

[Course home](../README.md) · [Session 5 · Risk management and stop rules](../lectures/05.md)

On March 18, 2018, an Uber test vehicle struck and killed Elaine Herzberg as she walked a bicycle across a road at night in Tempe, Arizona. The automated driving system detected an object 5.6 seconds before impact. **Could the team count those 5.6 seconds as time available for a human intervention?**

Imagine you are the product manager reviewing a proposal to resume road tests. Decide what evidence you would need before you could recommend approval.

## Reconstruct the final seconds

Read the [NTSB investigation report, HAR-19/03](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf). Start with the scene diagram on printed page 2 and the [vehicle data on pages 15–17](https://www.ntsb.gov/investigations/AccidentReports/Reports/HAR1903.pdf#page=27). Compare the timeline with the operator video analysis and the board's probable cause finding.

| Time relative to impact | What investigators reconstructed |
| --- | --- |
| 5.6 seconds before | The system initially classified the object as a vehicle. |
| 3.8 to 2.6 seconds before | The classification switched between vehicle and “other,” then changed to bicycle. Each change discarded the previous tracking history. |
| 1.5 seconds before | The system treated the object as stationary and planned to pass to its right. |
| 1.2 seconds before | The system recognized an imminent collision. Its design suppressed emergency action for one second. |
| 0.2 seconds before | An audible alert sounded. The system planned a gradual slowdown. Investigators could not establish whether it began before the operator took over. |
| 0.02 seconds before | The operator began steering left. |
| 0.7 seconds after | The operator applied the brakes. |

## Map the risks

Use the [original class worksheet](https://docs.google.com/document/d/1-GheuR6n8XUByHLguZuI2-Y7sk6zr2vPzkGwiKXsZpk/edit) or copy the table below. Cite a page or timestamp for each observation. Label any assumption or hypothetical scenario explicitly. The investigation identified no deliberate interference. For the security row, consider a hypothetical risk separately from the crash findings.

| Risk | Who could be harmed, and how? | Evidence or assumption | Proposed safeguard | How would you test it? |
| --- | --- | --- | --- | --- |
| Ethics | | | | |
| Model | | | | |
| Security | | | | |
| Product and operations | | | | |

**Optional source check.** Ask the [course NotebookLM](https://notebook.google.com/notebook/52761ed2-668b-46cd-91c9-1be20ea06dea) “When did the system first detect an object, recognize a collision risk and alert the operator? Cite the evidence for each.” Compare each answer with the NTSB timeline. Flag any claim the report leaves uncertain.

## Discuss in class

1. **Detection and prediction.** What did the sensors establish? What did the system infer about the object's path? Which entry in the timeline would you use to challenge the claim that a better object label alone would have prevented the crash?
2. **The handoff.** Mark the first detection, the first recognition of danger and the audible alert on separate lines. What information did the operator have at each point? How would you test whether someone could intervene in time?
3. **Independent safeguards.** Look up how Volvo's built-in emergency braking worked during automated operation. What trade-off did the team face over unnecessary braking? Which safety claim would you test independently of the model?
4. **The decision to restart.** Which failure stands out most to you? Propose one change and a test that could reveal its limits. Specify the signal you would monitor, the threshold that would stop testing, who can call a halt and what evidence they would need to restart.

**Bring one recommendation to the discussion.** Ask another team to name a circumstance in which your proposed safeguard could fail. Explain whether that changes your recommendation.
