# Zillow Offers · What changes when a forecast becomes a bid?

[All cases](README.md) · [Week 5 · Risk management](../lectures/05.md) · [NotebookLM · Zillow Offers](https://notebook.google.com/notebook/a12e4e7d-e715-4c7e-914d-d1fb14b14a44)

A homeowner can turn down your offer. You have to buy every house whose seller accepts, subject to the contract. **If your estimates are accurate on average across a city, how accurate will they be on the homes you actually buy?**

## Start with three homes

Here is an invented market. Each seller knows what they could receive through a conventional sale and accepts an instant offer at least as high as that amount. Ignore fees, repairs and the value of convenience for one round. Assume the conventional sale value is also what you could get at resale.

| Home | Conventional sale value | Your offer |
| --- | ---: | ---: |
| A | $390,000 | $410,000 |
| B | $400,000 | $400,000 |
| C | $410,000 | $390,000 |

1. Compute the average signed error on **all offers** and again on **accepted offers**. Which number belongs in a forecast of cash needs?
2. Repeat if each seller values the speed and certainty of an immediate sale at $10,000. How much would you have to change the assumption before a different set of homes sells?
3. Add a repair bill and an extra month of carrying costs. Which parts of the loss could a more accurate price model address? Which would require an operational change?

## Reconstruct the business decision

First, [make the October 2021 decision using the dated company announcements](../assignments/05-zillow.md). Record your recommendation before reading the retrospective accounts below.

- [The rise and fall of Zillow Offers](https://docs.google.com/document/d/1epgvF4pNAJtuAWh2hof1DW_SFfKWcN-disksjoi9C20/edit) introduces the iBuying business and the sequence of decisions. Identify a claim you could have checked using data available when an offer was made.
- [Why didn't this kill Opendoor?](https://docs.google.com/document/d/1yUhRmZ9184DTDv-zevTYJF47shjXqy0K/edit) makes a competing argument about execution. List one difference in how the firms operated and one reason a comparison of the two firms might mislead you.
- [NotebookLM discussion](https://notebook.google.com/notebook/a12e4e7d-e715-4c7e-914d-d1fb14b14a44) · Ask for specific evidence supporting three explanations for the losses. Consider forecast error, the pace of purchases and renovation delays. For each explanation ask when management could first have seen the signal and what evidence cuts against it.

**Challenge the chart.** Review the [NotebookLM case slides](https://drive.google.com/file/d/1zGH_8T5jFE4SlNKcqN_nYwmJpAFKc_23/view) as a fact-checking exercise. Some chart labels are inconsistent. Inspect the quarters on page 3, company labels on page 11 and the scale on page 13. Check a number against the original financial release before using it in your argument.

Finish with a [stop rule](../lectures/05.md) that can act before all the homes have sold. What happens to offers already accepted when the rule fires?
