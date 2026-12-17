# 3. Tune a photo-attendance assistant

[Course](../README.md) · [Fairness and explanations](../lectures/03.md) · [Synthetic CSV](../labs/attendance.csv)

An instructor wants to spend less time checking attendance. The system suggests names from a classroom photo. The instructor decides who was there. How much should the system preselect?

This public version uses a small, entirely invented dataset. No images, student records or face recognition software are needed. The matching scores are supplied.

## Read the file

There is one row per **roster member per session**. Each cohort meets twice. A row contains up to two detections for which that member ranked first. A blank set of fields means there was no such detection. The scores refer to the top candidate and the runner-up for the same detection. A score is a similarity measure, not a probability.

For each detection, use the following rules in order.

1. **Recognized** if the best score is at least `MATCH`, the difference between the best and second scores is at least 0.05, and quality is good. Round the difference to two decimal places to avoid spreadsheet rounding artifacts.
2. **Uncertain** if it failed recognition but the best score is at least 0.30. This includes poor-quality detections with high scores.
3. **Unknown** otherwise. Treat empty detection slots as no evidence.

Combine the detections. If **any** is recognized, mark the member **preselected**. Otherwise, if any is uncertain, mark **check**. All remaining rows are **not seen**. Do not count a person twice in one session. Someone who arrived late or sat outside the frame may be missing from the photo.

## Compare policies

Start with `MATCH = 0.45`. For each cohort, cross-tabulate the three suggestions against the instructor’s register. Count present and late as in the room, absent and excused as out. Check that your six cells add up to the full cohort across both sessions.

Repeat for 0.50, 0.40, 0.35 and 0.30, keeping the margin and uncertainty cutoff fixed. At each setting report the following.

| Measure | What to count |
| --- | --- |
| Preselected | All rows the system flags as present |
| False presents | Preselected rows marked absent or excused |
| Coverage | Correctly preselected in-room rows divided by all in-room rows |
| Review queue | Rows marked check, with not-seen rows reported separately |

Identify when a false present first appears as you lower the cutoff. Choose a setting for each policy.

- The pilot will accept no observed false presents in either cohort.
- The instructor will verify every preselection and will tolerate a stated increase in errors for greater coverage.

## Make the product decision

Write a one-page recommendation and attach your counts or spreadsheet. Quantify the change from 0.45. For **A03 in A1** and **B04 in B1**, explain which rule matters, whether a lower cutoff helps and what a reviewer would need to see. Consider the cost of each error to the student as well as to the instructor.

What could explain a difference between cohorts? Propose a monitoring rate with an explicit denominator and a trigger for action. Describe how a student could correct a miss. Design a prospective check on a new cohort. The register records attendance, not the identity behind each detection, and you have already inspected both cohorts.
