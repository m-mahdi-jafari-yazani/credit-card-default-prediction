# Dataset: Default of Credit Card Clients

## Overview

- Subject: default payments of credit card clients in Taiwan, with monthly data from April to September 2005.
- Task: binary classification. Predict whether a client defaults on the payment next month.
- Size: 30,000 clients, 23 features and 1 target. No missing values.

## Source and license

- Page: https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients
- Creator: I-Cheng Yeh. Donated to the UCI Machine Learning Repository on 25 January 2016.
- License: Creative Commons Attribution 4.0 International (CC BY 4.0).
- Dataset citation: Yeh, I. (2009). *Default of Credit Card Clients* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H
- Introductory paper: Yeh, I. & Lien, Che-hui (2009). "The comparisons of data mining techniques for the predictive accuracy of probability of default of credit card clients." *Expert Systems with Applications*.

## Variables

All amounts are in NT dollars (New Taiwan dollars). The monthly columns cover April to September 2005.

| UCI name | Column in file | Description |
|----------|----------------|-------------|
| - | ID | Record identifier |
| X1 | LIMIT_BAL | Amount of given credit (individual and family/supplementary credit) |
| X2 | SEX | Gender: 1 = male, 2 = female |
| X3 | EDUCATION | 1 = graduate school, 2 = university, 3 = high school, 4 = others |
| X4 | MARRIAGE | 1 = married, 2 = single, 3 = others |
| X5 | AGE | Age in years |
| X6-X11 | PAY_0, PAY_2 ... PAY_6 | Repayment status per month, from September to April |
| X12-X17 | BILL_AMT1 ... BILL_AMT6 | Bill statement amount per month, from September to April |
| X18-X23 | PAY_AMT1 ... PAY_AMT6 | Amount of previous payment per month, from September to April |
| Y | default payment next month | Target: 1 = default, 0 = no default |

The target is documented only as "default payment (Yes = 1, No = 0)" in the month after the last observed month (October 2005). The page does not give a formal definition of default (for example, a number of days past due).

### Repayment status codes (PAY_*)

Documented codes: -1 = paid duly, 1 = payment delay of one month, 2 = delay of two months, and so on up to 8, and 9 = delay of nine months or more. The page does not define the codes 0 and -2.

#### Undocumented repayment codes (-2 and 0)

The data contains the codes -2 and 0, which together cover most client-months (58% to 72% of the rows in each column). The code 9 never appears.

Their meaning is not documented by the dataset authors. The interpretation below comes from a public discussion of the dataset (Kaggle thread "missing values (-2, 0) not in measurement scale") and is consistent with the amounts in the data, but it is unofficial.

| Code | Interpretation | Evidence in the data |
| --- | --- | --- |
| -2 | Balance paid in full and no new transactions in the period | In about half of the cases the previous bill is zero or negative; when there is a previous bill, it is paid in full in 95% of cases |
| -1 | Balance paid in full, but new transactions are not yet due (documented as "pay duly") | The previous bill is paid in full in about 76% of cases |
| 0 | At least the minimum payment was made and a revolving balance remains | The median payment is about 5% of the previous bill; it is almost never paid in full |

Notes:

- The interpretations are descriptive. The codes are kept as they are in the cleaned data and are not merged with other codes.
- The match with the amounts is not perfect (for example, some clients with -1 pay nothing), so the status is not a deterministic function of `BILL_AMT` and `PAY_AMT`.
- Code 1 is frequent only in `PAY_1` (September) and almost absent in the other months, so `PAY_1` may be encoded differently from the other repayment columns.

### Months

The page states the months for the first, second and last columns of each group (September, August and April). The months in between are inferred from the column order: PAY_0, BILL_AMT1 and PAY_AMT1 are September, and PAY_6, BILL_AMT6 and PAY_AMT6 are April.

The numbering runs from the most recent month (1) to the oldest (6). A payment in month t normally settles the bill of the previous month (`BILL_AMT` of month t+1 in this numbering); this timing is an inference, not stated on the page.

## Notes on the file

- The page offers a ZIP archive that contains one Excel file (`default of credit card clients.xls`). In this project it is stored as `data/raw/default_of_credit_card_clients.xls`.
- The first row holds the labels X1 to X23 and Y. The real column names are in the second row, so the file is read with `header=1`.
- The column names in the file differ from the UCI names. There is no `PAY_1`; the first repayment column is called `PAY_0`.

## Observations from our analysis

These points come from `notebooks/01_data_overview.ipynb`. They are not part of the UCI documentation.

- 35 duplicated rows (excluding ID).
- Target imbalance: 6,636 defaults (22.12%) vs 23,364 non-defaults (77.88%).
- EDUCATION contains the undocumented codes 0, 5 and 6 (14, 280 and 51 rows).
- MARRIAGE contains the undocumented code 0 (54 rows).
- PAY_* columns contain the undocumented codes -2 and 0. The documented code 9 never appears.
- BILL_AMT columns contain negative values (between 590 and 688 rows per column).
- PAY_AMT and BILL_AMT columns are strongly right-skewed with large outliers.

## Sensitive attributes

SEX, EDUCATION, MARRIAGE and AGE are personal demographic attributes. Their use in a credit risk model should be considered carefully (fairness).

## Cleaned dataset

Produced by `notebooks/02_data_cleaning.ipynb` and saved to `data/interim/cleaned.csv` (not tracked by git).

| Change | Details |
| --- | --- |
| Renamed columns | `PAY_0` to `PAY_1`; `default payment next month` to `default` |
| Index | `ID` is the index, not a feature |
| Data types | `PAY_AMT1-6` converted from float to integer |
| EDUCATION | Undocumented codes 0, 5 and 6 merged into 4 (others) |
| MARRIAGE | Undocumented code 0 merged into 3 (others) |
| Duplicated rows | Kept (mostly dormant accounts, not data errors) |
| PAY_1-6 | Undocumented codes -2 and 0 left unchanged |
| BILL_AMT1-6 | Negative values left unchanged |

Rationale:

- **EDUCATION:** the codes 0, 5 and 6 are rare (345 rows in total) and "others" is the only documented category for values outside 1 to 3.
- **MARRIAGE:** the code 0 is rare (54 rows, 0.18% of the data) and has no documented meaning, so it is merged into the documented category "others".
- **PAY_1-6:** the codes -2 and 0 are the majority of the values and have a plausible meaning (see above), so merging them would remove information.
- **BILL_AMT1-6:** negative values have no documented meaning; they are kept and handled in later steps.

No rows are removed. The train/test split is done in the next notebook.

## Train/test split

Done in `notebooks/03_data_split.ipynb`: a stratified 80/20 split with seed 42, saved to `data/processed/` (not tracked by git). The test set is not used until the final evaluation.
