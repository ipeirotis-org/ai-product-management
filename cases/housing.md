# Facebook housing ads · Who actually saw the apartment?

[All cases](README.md) · [Week 3 · Fairness and explainability](../lectures/03.md)

A landlord places an ad for an apartment. Everyone in the area is eligible to see it. The campaign runs out of money in a day and nearly everyone who sees the ad comes from just a few neighborhoods. **Did the platform give people a fair chance to apply?**

## Separate two product decisions

**Targeting.** An advertiser chooses who can be considered. In 2019 Facebook settled discrimination complaints and agreed to restrict the options available for US housing, employment and credit ads. The changes included removing age, gender and ZIP code targeting for these ads and requiring a minimum radius of 15 miles for location targeting. These were changes to the controls available to advertisers at the time.

**Delivery.** Once someone is eligible, the platform still decides which ad to show. A limited budget, auction prices and estimates of who will respond can concentrate impressions. In experiments with real campaigns, Ali and colleagues observed differences in delivery by race and gender even with inclusive targeting. The content of the ad and the budget mattered. A later US government case focused on housing ad delivery as well as audience selection. The parties settled in 2022.

## Audit a campaign

Here are invented counts for two areas. Reach counts each person only once. Assume for now that every eligible person was active while the ad ran.

| Area | Eligible people | People reached | People who clicked | Applications |
| --- | ---: | ---: | ---: | ---: |
| East | 6,000 | 1,800 | 90 | 18 |
| West | 4,000 | 400 | 40 | 8 |

1. Calculate each area's share of the eligible audience and of the reached audience. Then compute reach per eligible person, clicks per person reached and applications per click. Which comparison would you want to see as a prospective tenant? Which would the advertiser see on a typical dashboard?
2. The platform reports that visitors from West are twice as likely to click when reached. Can you infer how the remaining people in West would respond? What else do you need to know about when people came online and the auctions the campaign entered?
3. Propose a test that holds eligibility, creative and budget fixed while varying the delivery objective. Define the comparison population and specify how you would detect a loss of opportunity. Explain why geography alone cannot establish discrimination against a particular group.
4. The landlord wants more applicants. The platform wants inexpensive clicks. A housing advocate wants broad access. Negotiate one delivery rule and one audit that could show where it falls short.

## Readings

- [Jan and Dwoskin, *The Washington Post*, March 19, 2019](https://www.washingtonpost.com/business/economy/facebook-agrees-to-dismantle-targeted-advertising-system-for-job-housing-and-loan-ads-after-discrimination-complaints/2019/03/19/7dc9b5fa-4983-11e9-b79a-961983b7e0cd_story.html) on the changes to ad targeting.
- [Ali et al., *Discrimination through optimization* (2019)](https://arxiv.org/abs/1904.02095). Identify the decisions the researchers could manipulate as advertisers and those that remained inside the platform.
- [US Department of Justice, *United States v. Meta Platforms*](https://www.justice.gov/crt/case/united-states-v-meta-platforms-inc-fka-facebook-inc-sdny). Compare the allegations, settlement and subsequent plan for measuring delivery.

**Go back a generation.** Use the maps in [redlining and risk scores](redlining.md) to discuss what a location variable can carry forward from past decisions.
