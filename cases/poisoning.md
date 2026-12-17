# Training data poisoning · Can we trust this release?

[All cases](README.md) · [Week 5 · Risk management](../lectures/05.md) · [NotebookLM · Backdoors and training data poisoning](https://notebook.google.com/notebook/46f1deb4-35e7-483f-a886-6f99db3d2601)

A supplier sends a new batch of labeled examples. Your team uses them to update a model that routes urgent support requests to a specialist. Overall accuracy improves. A reviewer then notices that a small set of urgent requests repeatedly ends up in the ordinary queue. The team cannot trace which reviewers supplied the new labels.

**Do you release the update, keep the previous version, or suspend automated routing?** This is a hypothetical release meeting. An unusual error pattern warrants investigation. It does not establish intent.

## Decide what you know

A labeling mistake, a change in customer messages and deliberate manipulation of the training data can all affect the system. Data poisoning refers to intentional interference with training data. A backdoor can leave ordinary performance looking reassuring while causing a narrow set of inputs to receive an unexpected response.

Start with [NIST's overview of adversarial machine learning and mitigations](https://www.nist.gov/publications/adversarial-machine-learning-taxonomy-and-terminology-attacks-and-mitigations-0). Use the [case notebook](https://notebook.google.com/notebook/46f1deb4-35e7-483f-a886-6f99db3d2601) to find evidence for one control you would require before launch. Verify its limitations against the cited source.

| Question at the release meeting | Evidence to request |
| --- | --- |
| What changed between versions? | The approved data sources, batch history, review records and the versions used for training. |
| Which customers could be waiting? | A sample of ordinary and urgent queues reviewed independently, with time to resolution for each group. |
| Would the previous version help? | A comparison on independently labeled cases, including the cases that raised the concern. |
| What can we do while investigating? | The staff available for manual review, an owner for unresolved requests and a tested way to revert. |

## Defend a decision

1. Name an observation that would help you distinguish an accidental labeling problem from a change in the incoming requests. What would remain uncertain?
2. An engineer proposes checking every new batch against a fixed evaluation set. Which failures could still escape that check? Who maintains an independent sample?
3. Write down the decision, a time to revisit it and the evidence required to restore automated routing. Include a plan for requests already misrouted.

Compare with [Uber in Tempe](uber-tempe.md). The investigation of the crash found no evidence of deliberate interference. Which safeguards would still help when the cause of a failure is unknown?
