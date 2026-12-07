# Profit Analysis (PRDA-01) — Regression Project

Analysis of how **R&D**, **Administration** and **Marketing** spend affect the **profit** of 50 startups in California, Florida and New York.

## Key results
- Multiple linear regression: **R² = 0.951** (adjusted 0.948, p < 0.001)
- **R&D is the only significant driver**: about **+$0.81 profit per extra $1** of R&D (p < 0.001)
- Administration (p = 0.602) and Marketing (p = 0.105) are not significant once R&D is included
- State adds no explanatory power
- Validation: hold-out R² = 0.900, 5-fold cross-validation R² = 0.934

## Predictions
| R&D Spend | Administration | Marketing Spend | Predicted Profit |
|---|---|---|---|
| 21,892.92 | 81,910.77 | 164,270.70 | **$70,038** |
| 23,940.93 | 96,489.63 | 137,001.10 | **$70,555** |

## Files
| File | Description |
|---|---|
| `50_Startups_csv.csv` | Dataset (50 rows, 5 columns) |
| `Profit_Analysis_Report.docx` | Full written analysis |
| `Profit_Analysis_Presentation.pptx` | 12-slide presentation |
| `Regression_Output.txt`, `Regression_Coefficients.csv` | Model output |
| `Chart_*.png` | Charts and dashboard image |
| `Project_Analysis_Context.txt` | Short project summary |

## Method
1. Explored the data (summary statistics, correlations, scatter plots)
2. Fitted `Profit ~ R&D + Administration + Marketing` (OLS)
3. Tested State as an extra predictor
4. Validated with an 80/20 hold-out test and 5-fold cross-validation
5. Predicted profit for two new startups

## Limitations
Small sample (50), association rather than proof of cause, residuals not perfectly normal.
