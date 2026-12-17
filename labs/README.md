# Precision and recall in Excel

[Course home](../README.md) · [Lecture notes](../lectures/01.md) · [Priority Inbox assignment](../assignments/01-inbox.md)

The model scores are already there. Your job is to decide which scores should lead to action. Download the workbooks and open them in Excel with calculation enabled. If GitHub shows a file preview, use **Download raw file**.

## 1. Change the cost of a mistake

[Download the interactive workbook](precision-recall.xlsx)

There are 100 hypothetical ad opportunities. On the first sheet, columns C and D give each score and the observed label. Columns F–R compare cutoffs.

1. Find the row with the greatest net benefit. Record its precision, recall and accuracy. Does maximizing accuracy lead to the same decision?
2. In B7, change the cost of showing an ad to someone who will not buy from −1 to −3. Predict the direction of the change before you look at column R. What moved? What stayed fixed?
3. Restore B7. Change one observed label in column D and follow the effect across the table. Which counts change above and below that observation’s score?

Costs enter the workbook as negative amounts. A displayed zero for a fraction with a zero denominator is a spreadsheet convention. If the model flags no cases, precision is undefined.

## 2. Compare three decisions

[Download the scenario workbook](tradeoffs.xlsx)

Compare fraud detection, ad targeting and a hypothetical screening decision. These examples use illustrative costs for class discussion. For each sheet, identify what a positive means, who experiences each error, and which cutoff range maximizes net benefit in column N.

Change **only B5–B8** in this workbook. The confusion counts are precomputed for the supplied ranking. The printed threshold ranges are rounded. Use the counts for comparisons. Treat the short comments on the sheets as discussion prompts and revisit them after each change.

What if the operations team can handle only 15 flagged cases? Which rows remain feasible? What would you want to learn about the costs before acting?

## Other exercise data

- [Priority Inbox](inbox.csv) has ten fixed scores and binary labels for [Assignment 1](../assignments/01-inbox.md). A 1 denotes an important message.
- [Photo attendance](attendance.csv) has 32 invented member-session records for [Assignment 3](../assignments/03-attendance.md). The assignment explains each field and the review rules.
