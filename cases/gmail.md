# Gmail Priority Inbox · Did it save people time?

[Course home](../README.md) · [Session 1 · From a prediction to a product decision](../lectures/01.md) · [Priority Inbox assignment](../assignments/01-inbox.md)

Imagine you open a newsletter because it appears at the top of your inbox. You skim it, decide it could have waited and move on. What has Gmail just learned about you? **Would you have opened the same message if Gmail had put it at the bottom?**

## Revisit the 2010 launch

1. Watch [Google’s original Priority Inbox video](https://www.youtube.com/watch?v=5nt3gE9dGHQ). Write down the promise it makes to someone with a crowded inbox.
2. Read [Doug Aberdeen’s launch post](https://gmail.googleblog.com/2010/08/email-overload-try-priority-inbox.html). The original layout put important unread mail first, followed by starred conversations and everything else. Find a way for the reader to correct a mistake. What can the team learn from a correction that it cannot learn from an open?
3. Read Aberdeen, Pacovsky and Slater’s [*The Learning Behind Gmail Priority Inbox* (PDF)](https://storage.googleapis.com/gweb-research2023-media/pubtools/pdf/36955.pdf). In section 2.2, look for the conditions under which an interaction counts as evidence of importance. In section 4, find the authors’ explanation for why the system appeared more accurate when people used it.

## Audit the evidence

You are preparing a product review. A teammate proposes the headline *Personalization cut errors by 14 percentage points and saved users 15% of their email time.* Decide which parts you can defend.

| Source | Comparison | What the team reported |
| --- | --- | --- |
| Paper, table 1 | About 160,000 manual importance markings | Error rates of 45% for the global model, 38% with personal models and 31% with personal models and individual thresholds |
| Paper, section 4 | Google employees receiving similar volumes of mail, with and without Priority Inbox | Priority Inbox users spent 6% less time reading email overall |
| [Gmail team’s December 2010 update](https://gmail.googleblog.com/2010/12/priority-inbox-update-time-savings-new.html) | Median time in conversation view for people who used Priority Inbox versus people who did not | The team reported 15% less time reading email overall among users of the feature |

**In pairs, challenge the headline.**

- Which messages are people most likely to correct? Would you apply the 14-point difference to all incoming mail? Explain your reasoning.
- Could the 6% and 15% observations both be accurate? Compare the groups and the way each source summarizes time. What evidence would you need to claim the feature caused the difference?
- Suppose reading time falls because people overlook urgent messages. Propose one way to detect that harm even when the recipient never opens the email.

Bring a replacement headline and one proposed test to class. Then use the [ten-message exercise](../assignments/01-inbox.md) to decide how much a missed message should matter when choosing a threshold.

## Optional · Check a claim with NotebookLM

Open the [Priority Inbox course notebook](https://notebook.google.com/notebook/c5d7a599-c16f-4b44-a0b7-419e82a48023) with a Google account. Try this prompt.

> Audit this headline, “Personalization cut errors by 14 percentage points and saved users 15% of their email time.” For each number, identify the source, the people or messages counted, the comparison group and the outcome measured. Cite the passage or table. What evidence establishes whether users were randomly assigned? If the notebook lacks a source or the source leaves a question open, say so. Identify one statement in the headline that goes beyond the evidence.

Open one citation yourself and check whether it supports the wording in your replacement headline. You can complete the case using the linked originals alone.
