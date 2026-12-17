# Optum · Who gets a call from the care team?

[All cases](README.md) · [Week 3 · Fairness and explainability](../lectures/03.md)

A health system has more patients than its care managers can support. The program offers extra help coordinating appointments, monitoring chronic illness and arranging follow-up. The vendor gives the team a risk score for each patient. **What would it have to predict for you to use it to allocate those calls?**

## Read the score two ways

Suppose two patients have comparable medical needs. One has regular access to specialists. The other has difficulty taking time off for appointments and often goes without care. Next year's spending could be much higher for the first patient. A model that forecasts those bills accurately could consistently send help to the wrong person.

In the program studied by Obermeyer and colleagues, scores above the 97th percentile automatically flagged patients for extra help. At the cutoff, Black patients had an average of 4.8 active chronic illnesses compared with 3.8 for White patients, a 26.3% difference. The score put patients with quite different burdens of illness at the same point in line.

**Read Figure 1 before looking at the proposed fix.** The researchers estimated that if they held program capacity fixed and equalized illness burden at the threshold, the Black share of the automatically identified group would rise from 17.7% to 46.5%. Both percentages describe the composition of the selected group. The larger one comes from a calculation in the study. It does not measure enrollment after a rollout.

## Make the allocation decision

1. **Choose a target.** Compare predictions of total spending, potentially avoidable spending and the number of active chronic conditions. The paper trains alternatives using the same inputs. What would each target reward? Which patients could still be missed when diagnoses require a visit?
2. **Audit the boundary.** Request a chart review for patients just above and below the cutoff. What should reviewers assess without seeing the score? How would you learn about patients who rarely appear in the records?
3. **Decide what success means.** The sickest patient and the patient most likely to benefit from a call may be different people. How would you estimate the benefit of outreach? What would you track while you wait for outcomes?

Bring two plots you would ask the team to produce. Put the score on the horizontal axis of both. Choose one vertical axis for the vendor's prediction and one for the care team's objective. Sketch how the first plot could look reassuring while the second raises an alarm.

## Readings

- [Obermeyer, Powers, Vogeli and Mullainathan, *Dissecting racial bias in an algorithm used to manage the health of populations* (Science, 2019)](https://sendhil.org/wp-content/uploads/2020/01/Publication-67.pdf) · [Abstract](https://pubmed.ncbi.nlm.nih.gov/31649194/). Compare Figure 1 with the discussion of alternative labels.
- The article leaves the vendor unnamed. [Senator Wyden's 2024 statement, page 2](https://www.finance.senate.gov/wp-content/uploads/media/doc/02082024_wyden_statement.pdf#page=2) identifies Optum.

**Compare with [predictive policing](policing.md).** If a patient gets more visits after selection, what happens to the number of diagnoses in next year's training data?
