# JPMorgan and market surveillance · Which alerts get reviewed?

[Course home](../README.md) · [Session 4 · Managing the AI product lifecycle](../lectures/04.md)

An investigator has four hours to work through a queue of alerts. A new model finds more cases worth escalating in its first 30 recommendations. **Will the investigator get to them before the end of the shift?**

## What happened at JPMorgan

On September 29, 2020, the U.S. Department of Justice announced a deferred prosecution agreement with JPMorgan Chase over market manipulation involving precious metals and U.S. Treasuries. The conduct included spoofing, in which traders submitted orders they intended to cancel to give other market participants a misleading impression of demand or supply. The agreement involved more than $920 million across a criminal penalty, disgorgement and compensation for victims.

Read the [Justice Department's announcement](https://www.justice.gov/archives/opa/pr/jpmorgan-chase-co-agrees-pay-920-million-connection-schemes-defraud-precious-metals-and-us). Look for the changes JPMorgan made to its surveillance program. Why would the bank arrange independent reviews of both alerts that staff escalated and alerts they closed? What activity would still be missing from either sample?

## In class · Make a release decision

The bank, model and numbers below are fictional. They extend the [release meeting in Session 4](../lectures/04.md#in-class--run-the-release-meeting).

Two systems rank the same 500 cases. An independent team examined every case on either top-30 list. Here is the breakdown by rank. Each cell describes a block of 15 cases. Reviewers work in order, starting at rank 1.

| Cases in queue | Current rules · Review time | Current rules · Worth escalating | New model · Review time | New model · Worth escalating |
| --- | ---: | ---: | ---: | ---: |
| 1–15 | 120 min | 5 | 240 min | 7 |
| 16–30 | 120 min | 4 | 180 min | 7 |

1. **Choose the comparison.** Calculate the share worth escalating among each system's first 30 cases. Then compare the number an investigator could escalate in four hours. Which comparison would you present to the head of investigations? What could change if the cases differed in severity?
2. **Check the labels.** An escalation means a case merits further investigation. What would you need to know before treating it as evidence of misconduct? Design a small independent review of cases that neither system put in its first 30. Explain how you would select them and what you could learn.
3. **Choose a rollout.** Keep the current ranking, run the model in parallel without changing the live queue, or let it rank a limited share of cases. State what would make you expand, pause or reverse the rollout. Decide which decisions stay with an investigator.

## A correction arrives the next morning

A data provider revises yesterday's timestamps. One case already escalated by an investigator drops out of the model's top 30 when the team replays the day. The investigator wants to know what changed. The audit team wants to reproduce both rankings.

Sketch what the investigator should see. List the records you need to retain to explain the difference, and identify any data you can leave out. Who reviews the open case, and how will you prevent a replay from erasing work already done?

**Bring a one-page release recommendation.** Include the four-hour comparison, your rollout choice and a completed monitoring plan. For each signal, define the population and time window. Choose a person who can act on it.

| What could go wrong? | Signal and threshold | Owner and immediate action | Evidence needed to resume |
| --- | --- | --- | --- |
| Incoming records are incomplete or late | | | |
| Urgent cases wait too long | | | |
| Independent reviewers find missed cases | | | |

Swap plans. Ask the other team to walk through a rollback while yesterday's escalations are still open.
