# 1. Gmail Priority Inbox

[Course](../README.md) · [Lecture](../lectures/01.md) · [Excel lab](../labs/README.md)

[Case discussion and launch video](../cases/gmail.md) · [Gmail in NotebookLM](https://notebook.google.com/notebook/c5d7a599-c16f-4b44-a0b7-419e82a48023)

A user opens their inbox between meetings. Which messages should you put in front of them? Assume the mail has already passed the spam filter. Here a **positive** is an important message.

Read Aberdeen, Pacovsky and Slater, [*The Learning Behind Gmail Priority Inbox*](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/36955.pdf). Focus on sections 1, 2.1, the prose in 2.2, 2.4 and 4. Treat this as a historical design. You can skip the equations.

## Follow a message from arrival to feedback

1. **Labels.** Describe one implicit behavior and one explicit correction that could tell us whether an email mattered. What would you want to know before treating silence as evidence that it did not?
2. **Prediction time.** Consider subject words, the user’s past reply rate to the sender, earlier participation in the thread, and a reply to this email tomorrow. Which are available at arrival? How could you use each later?
3. **Learning.** In plain language, explain how training uses earlier messages, what it produces, and what the system does when the next message arrives.
4. **Action.** How does a threshold turn a score into an inbox decision? How do a star and unread status differ from that prediction? Can the screen change without retraining?
5. **Value.** Describe a false alarm and a missed message from the user's perspective. Why might an open be misleading? Choose a product outcome and explain how you would tell whether the feature improved it.

## 6. Choose a threshold

These ten hypothetical messages were held out of training and had time to accumulate feedback. The scores rank messages. They need not be calibrated probabilities.

| Message | Score | Observed importance |
| --- | ---: | --- |
| A | 0.95 | Important |
| B | 0.90 | Important |
| C | 0.82 | Unimportant |
| D | 0.74 | Important |
| E | 0.68 | Unimportant |
| F | 0.61 | Important |
| G | 0.55 | Unimportant |
| H | 0.43 | Important |
| I | 0.31 | Unimportant |
| J | 0.12 | Unimportant |

[Download the ten rows as CSV](../labs/inbox.csv). Surface a message if its score **equals or exceeds** the cutoff. Keep the scores and labels fixed.

| Cutoff | TP | FP | TN | FN | Precision | Recall | Cost A | Cost B |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0.80 | | | | | | | | |
| 0.60 | | | | | | | | |
| 0.40 | | | | | | | | |

Precision is TP / (TP + FP). Recall is TP / (TP + FN). Round percentages to one decimal place.

- **A.** A distraction costs one unit. Missing important mail costs three.
- **B.** A distraction costs four units. Missing important mail costs one.

For each scenario, multiply the number of each error by its cost and add the two amounts. Which cutoff would you ship? Why might the decision change even though the scores never moved? Once you have selected a cutoff here, what fresh evidence would you want before deploying it?

**Deliverable** — Short answers to all six questions, including your completed table and recommendation.
