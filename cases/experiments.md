# Google and Netflix · Who gets credit for the click?

[Course home](../README.md) · [Session 2 · Experimentation and product metrics](../lectures/02.md) · [Netflix assignment](../assignments/02-netflix.md)

A team makes one part of a page more prominent. People click it more often. **Did the team help anyone do something they would otherwise have missed?**

## Google’s 41 shades of blue

Google used slightly different blues for advertising links in Search and Gmail. When the team tested alternatives, clicks varied with the shade. Designer Doug Bowman wondered why so much design effort went into choosing among 41 blues. Google executive Dan Cobley later attributed an extra $200 million in annual ad revenue to the change.

Read [Alex Hern’s account in *The Guardian*](https://www.theguardian.com/technology/2014/feb/05/why-google-engineers-designers). Separate what the team could observe during the test from what Cobley had to assume to put a dollar figure on a year of traffic.

**Take the advertiser’s seat.** You pay for each click and earn money when a visitor places an order. Sketch two ways a different blue could raise Google’s revenue. In one, you would gladly increase your ad budget. In the other, you would cut it. Which two numbers from your own store would you want to compare across the test groups? How would you count customers who would have reached you through an unpaid result?

## Netflix’s competing rows

In their [2015 account of the Netflix recommender](https://doi.org/10.1145/2843948), Carlos Gómez-Uribe and Neil Hunt describe two decisions that shape the home page. One algorithm ranks titles within a row. Another chooses which rows appear and in what order. For example, a viewer who stopped a film halfway through might want to finish it tonight. Moving **Continue Watching** down the page makes room for a new recommendation, but it also makes that film harder to find.

### In pairs · Audit a launch claim

The following numbers are invented for class. A streaming service randomly assigns accounts to two layouts. Layout B moves **Recommended for You** above **Continue Watching**. Both layouts offer the same titles in each row. For each account, record only its first play in the next 24 hours, or no play if it starts nothing.

| First play came from | A · Current layout | B · New layout |
| --- | ---: | ---: |
| Recommended for You | 2,000 | 2,600 |
| Continue Watching | 3,000 | 2,500 |
| Search or another row | 1,500 | 1,350 |
| No play | 3,500 | 3,550 |
| **Accounts assigned** | **10,000** | **10,000** |

The recommendations team reports a **30% increase in starts from its row** and asks for the top spot permanently.

1. **Reconstruct the claim.** Show the arithmetic behind 30%. Now calculate the share of all assigned accounts that started anything in each layout. Report the difference in percentage points.
2. **Follow the missing starts.** How much of the gain in the promoted row is offset by changes elsewhere? Can the table tell you which users switched rows? Explain why a comparison limited to people who clicked the promoted row might mislead you.
3. **Challenge the interpretation.** One partner argues that B helped people discover something new. The other argues that B interrupted people trying to finish a show. Pick one event to log *before* the layout is shown and one outcome to measure afterward that could distinguish those stories. What uncertainty would you want reported before acting on the difference?
4. **Write the decision.** Give the product lead two sentences. State what the experiment supports and what further evidence would change your recommendation. Then replace the two rows with paid and unpaid search results. Which part of your argument still holds?

## Read further

- In [Gómez-Uribe and Hunt](https://doi.org/10.1145/2843948), compare the home pages in figures 1 and 2 with the discussion of page construction in section 2.6. The paper may require library access.
- In [*Trustworthy Online Controlled Experiments*](https://experimentguide.com/), Ron Kohavi, Diane Tang and Ya Xu discuss which users to include in an analysis in chapter 20 and how to assess longer-term effects in chapter 23. Use those questions when you move from this layout test to the [Netflix product memo](../assignments/02-netflix.md).
