# Redlining and the design of a risk score

[Course home](../README.md) · [Session 3 · Fairness, accountability and explainability](../lectures/03.md)

Two families with the same income and savings want to buy comparable homes across the street from each other. A line on a map places one house in a neighborhood graded C and the other in a neighborhood graded D. **What would a lender have to believe to treat one family as a worse credit risk?**

## Read the map as a product

In the 1930s, the Home Owners' Loan Corporation (HOLC) mapped neighborhoods across the United States. The maps compressed local assessments of mortgage security into four grades. The labels below reflect the appraisers' judgments.

| Grade | Map color | Historical label |
| --- | --- | --- |
| A | Green | Best |
| B | Blue | Still desirable |
| C | Yellow | Definitely declining |
| D | Red | Hazardous |

The appraisers described buildings and local economic conditions. They also treated the racial and ethnic makeup of neighborhoods and the arrival of new residents as evidence about investment risk. An underwriter consulting only the color could act on those assumptions without ever reading them.

Notice the change in the unit of analysis. A neighborhood grade describes an area. A mortgage decision affects a particular household. Even an accurate forecast of neighborhood prices would leave open whether this borrower could make the payments.

## What happened after the map was drawn?

Limited access to mortgages can reduce the pool of potential buyers. Fewer sales and less financing for repairs can depress property values. A later appraisal can then use those lower prices as evidence for continued caution. Families who miss out on homeownership also miss opportunities to build equity that could help their children buy homes.

Researchers [comparing neighborhoods across HOLC boundaries](https://www.chicagofed.org/publications/working-papers/2017/wp2017-12) found lower homeownership and property values on the lower-graded side in subsequent decades. A [follow-up study linking children in the 1940 census to adult records](https://www.chicagofed.org/publications/working-papers/2022/2022-13) found less schooling and lower adult incomes among children on that side.

How much did the maps themselves cause? Lending discrimination predated them. [Historical loan records from three cities](https://www.chicagofed.org/research/content-areas/mobility/policy-brief-federal-housing-programs-redlining) show that HOLC made many loans in areas it later graded C or D. The Federal Housing Administration used its own criteria to exclude many Black borrowers and urban neighborhoods from mortgage insurance. A red polygon alone cannot tell you who saw the map or why a particular loan was denied.

## In class · Follow one boundary

1. Open [Mapping Inequality](https://dsl.richmond.edu/panorama/redlining/). Find two adjoining areas with different grades and available area descriptions. Record the city and area IDs. The archive contains racist language. Paraphrase the appraisers' assumptions in your own words.
2. Identify a physical observation, a claim about residents and a forecast. Which one could an inspector verify on a visit? What evidence would you need to test the forecast?
3. Find the same city in [Not Even Past](https://dsl.richmond.edu/socialvulnerability/). Compare the historical grades with present-day social vulnerability. Suggest one explanation for the pattern you see and a comparison that could challenge it.

## From a mortgage map to a housing feed

A housing platform allows everyone in a city to see an apartment ad. It then gives more impressions to people likely to click, based on earlier campaigns. [Ali and colleagues](https://arxiv.org/abs/1904.02095) found disparities in Facebook ad delivery even when advertisers chose inclusive audiences.

Draw the path from eligibility to seeing the ad, clicking and applying. If a neighborhood rarely saw earlier ads, what can you infer from its low number of clicks? Propose one change to delivery and one metric that would reveal who gains access. Name the denominator before choosing a target.
