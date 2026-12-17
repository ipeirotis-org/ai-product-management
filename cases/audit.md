# A simple guide to testing for discrimination

[Course home](../README.md) · [Session 3 · Fairness, accountability and explainability](../lectures/03.md)

A bank reports that borrowers in one group repay their loans more often. A product manager suspects the bank requires stronger evidence of creditworthiness from that group. **What else would you need to know before accepting that explanation?**

## Start with two denominators

Take applications from the same period for the same loan product. Give every loan the same amount of time to reach the repayment milestone.

| Test | Rate to compute for each group | What could mislead you? |
| --- | --- | --- |
| Benchmark test | Approvals / applications | Groups can differ on relevant information missing from the audit. |
| Outcome test | Repaid loans / approved loans | The average among approved borrowers can differ even with the same approval threshold. |

The decision rate describes who gets through the door. The outcome rate describes how those selected fare. You usually cannot observe whether someone who was turned down would have repaid.

## Why the average can mislead

Suppose a lender approves anyone with at least an 80% chance of repayment. Here are the estimated probabilities for two hypothetical applicant pools. Assume the estimates are accurate.

| Pool | Five applicants' repayment probabilities | Average among approved applicants |
| --- | --- | ---: |
| A | 50%, 60%, 80%, 85%, 90% | 85% |
| B | 50%, 60%, 80%, 95%, 98% | 91% |

Both pools have three approvals and the same borderline borrower. Two stronger borrowers in B raise its expected repayment rate. The outcome test alone could suggest a stricter standard for B. This is **inframarginality**. The average includes applicants far above the cutoff, even though we want to learn about the cutoff itself.

## Combine the tests

Gaebler and Goel's **robust outcome test** looks for two signals pointing to the same double standard. For loans, a group approved **less often** whose approved borrowers repay **more often** faces a higher threshold under the model's assumptions. For a burdensome action such as a police search, the direction reverses. More searches and fewer discoveries per search suggest a lower threshold of suspicion.

Why does this work? Imagine lining up everyone by their true chance of a successful outcome given the information available to the decision maker. The key assumption is that the share of people from one group moves in only one direction as you move up that line. It may rise, fall or stay flat. A group concentrated at both extremes but rare in the middle would violate this assumption, called the **monotone likelihood ratio property**.

Under that ordering, a common cutoff would favor the same group on both rates, or yield ties. Opposite movements reveal which group faced the tougher cutoff. The basic argument assumes decisions follow thresholds and outcomes are measured consistently. When the two tests disagree or a rate ties, the result is **inconclusive**. The test can miss real differences and does not estimate the size of a threshold gap.

## California police searches

The authors analyzed **2.8 million stops in 2022 across 56 California law enforcement agencies**. Within each agency, they compared searches per stop and contraband discoveries per search. Relative to White people stopped, the joint test indicated a lower search threshold for Black people in 33 agencies and for Hispanic people in 32. These comparisons can overlap.

Some information was recorded only after a search, so the authors could not directly verify the ordering assumption in these data. The analysis concerns the search decision conditional on a stop. It leaves the initial decision to stop someone open for a separate audit.

## In class · What would you flag?

These counts are fictional. Each row describes a group within a district.

| District | Group | Stops | Searches | Searches finding contraband |
| --- | --- | ---: | ---: | ---: |
| North | A | 10,000 | 800 | 120 |
| North | B | 10,000 | 400 | 100 |
| South | A | 10,000 | 800 | 240 |
| South | B | 10,000 | 400 | 100 |

1. Compute both rates for each row. Compare groups within each district. Where would the two tests lead you to different conclusions?
2. Apply the robust test. Which decision would you investigate first? Explain what an inconclusive result leaves unresolved.
3. A colleague proposes counting discoveries per **stop** instead. What two decisions or outcomes would that ratio combine? What information would disappear?
4. Before reporting a finding, describe how you would check sampling uncertainty, inconsistent reporting and the plausibility of the ordering assumption.

Read [Johann D. Gaebler and Sharad Goel, *A simple, statistically robust test of discrimination*](https://pmc.ncbi.nlm.nih.gov/articles/PMC11912395/) (PNAS, 2025, DOI 10.1073/pnas.2416348122). Compare the lending example in Figure 1 with the agency results in Figure 4.
