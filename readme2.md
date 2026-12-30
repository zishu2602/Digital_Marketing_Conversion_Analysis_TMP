# Digital Marketing Conversion Analysis: An Exploratory Data Analysis

## Problem Statement

Marketing teams spend across many channels and campaign types without always knowing what is linked to conversion. This project analyses **8,000 customer records** to find which campaign, spending and engagement factors are associated with conversion, and where budget and effort could be better directed. This is the kind of question digital marketing agencies such as WebFX and KlientBoost work on.

**Approach**

1. **Cleaning:** checked data types, missing values and duplicates (none missing, no duplicates).
2. **Feature engineering:** added `Total_Engagement_Index`, `CTOR` (click-to-open rate), `Income_Bracket` and `Ad_Efficiency_Ratio`.
3. **Analysis:** univariate, bivariate and multivariate analysis.
4. **Statistical testing:** Pearson and Spearman correlation, Chi-square, Mann-Whitney U, Kruskal-Wallis and logistic regression.
5. **Business questions:** channel efficacy, ad spend return, customer value, engagement and campaign type.

## Summary of Findings

**Overall performance**
- **87.65%** of customers converted (7,012 of 8,000), so the classes are highly imbalanced.
- Total ad spend was **$40.01M**, or about **$5,706 per conversion**.

**What is associated with conversion**
- **Campaign type:** Conversion campaigns converted at **93.4%**, against about **86%** for Awareness, Consideration and Retention (Chi-square p < 0.001). They also had the lowest cost per conversion (**$5,312**).
- **Converters vs non-converters (medians):** click-through rate **0.16 vs 0.10**, previous purchases **5 vs 3**, loyalty points **2,553 vs 1,969**, website visits **25 vs 20**.
- **Website engagement:** conversion rose from **80.2% to 91.5%** between the lowest and highest quartiles of time on site. Gains levelled off at higher engagement.
- **Email engagement:** conversion rose from about **80% to 91%** between the lowest and highest quartiles of email opens and clicks. The correlation is weak (r ≈ 0.13).
- **Ad spend:** converters had a higher median spend (**$5,250 vs $3,555**). The correlation is weak (r = 0.12), and the analysis found no evidence of diminishing returns.

**What shows little or no relationship**
- **Channel:** Referral had the highest conversion rate (**88.31%**) and PPC the lowest cost per conversion (**$5,612**). The differences in conversion are not statistically significant (p = 0.59).
- **Income:** it has almost no relationship with previous purchases or loyalty points.
- **Click-through rate vs conversion rate:** there is almost no correlation (r = -0.008).
- **Website visits and social shares:** neither is meaningfully correlated with loyalty points.

**Recommendations**
- Test Referral and PPC with controlled experiments before moving budget.
- Do not raise ad spend across the board; test increases in small steps.
- Improve email content and the website journey, especially for low-engagement customers.
- Start collecting revenue and campaign dates so that return on ad spend and trends can be measured.

## Limitations

- The findings are associations, not proof of cause.
- There is no revenue data, so profitability and ROAS cannot be measured.
- There are no timestamps, so trends and customer journeys cannot be analysed.
- `AdvertisingPlatform` and `AdvertisingTool` are masked as confidential.

## How to Run

1. Open the notebook in Google Colab or Jupyter.
2. Unzip `digital_marketing_campaign_dataset.csv.zip` and place the CSV in your Google Drive (`MyDrive`), or change the file path in the loading cell.
3. Run the cells in order. The last section uses the cleaned data file, `cleaned_marketing_data(1).csv`.

**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels
