# Amazon hiring · Who makes the shortlist?

[All cases](README.md) · [Week 3 · Fairness and explainability](../lectures/03.md)

A recruiter has time to read five of 100 applications. An experimental tool gives each résumé one to five stars and puts the top five first. A manager points out that a person still conducts every interview. **At what point in this process can a ranking decide someone's chances?**

## What the reporting established

In 2018, Reuters described Amazon's efforts to build a recruiting system using patterns in a decade of résumés submitted to the company. Most came from men. According to people familiar with the project, models for some technical roles penalized the word “women's” and downgraded graduates of two women's colleges. Engineers addressed particular terms, but other features could play a similar role. Amazon ultimately abandoned the effort.

Distinguish the prototype from the hiring process. Sources told Reuters that recruiters looked at recommendations alongside other evidence. Amazon declined to comment on the tool. The story does not establish that anyone was automatically rejected below a threshold. The five-person shortlist above is our classroom scenario.

## What outcome can you observe?

Start with everyone qualified for the job. Draw successively smaller groups for people who applied, were interviewed, received an offer, joined and stayed long enough for a performance review. Mark where historical practices influenced each step.

A résumé from a past applicant tells you what an application looked like. A favorable hiring decision tells you what a recruiter preferred. A performance rating is available only for a selected group, and also reflects assignments and management. Which of those outcomes, if any, would you use as a training label?

## Review the proposed fix

1. **Run a paired test.** Create two fictional résumés with identical experience. In one, name a leadership role in a women's engineering society. In the other, describe the same responsibilities without the society name. Record how the scores and shortlist positions change when you vary only that wording. What could a passing result still miss?
2. **Test the cutoff.** A candidate drops from fourth to sixth when the other applicants change. Another drops from 60th to 80th. Which difference deserves more attention under the five-review limit? How would your answer change if recruiters reviewed every application?
3. **Look below the line.** Reserve time for independent reviewers to evaluate a random sample of lower-ranked candidates using a common work sample. Decide what reviewers may see. Which finding would make you suspend the ranking?
4. **Choose a product.** Would you let the tool rank, summarize evidence for a published rubric, or stay out of recruiting? Explain how someone who never receives an interview could discover and challenge an error.

## Read and compare

[Jeffrey Dastin's Reuters investigation, October 2018](https://globalnews.ca/news/4532172/amazon-jobs-ai-bias/) is the case reading. Make three columns for what the team built, what recruiters reportedly did and what remains unknown.

Compare with [Facebook housing ads](housing.md). A job seeker can be excluded before applying or during screening. Which logs would you need to distinguish the two?
