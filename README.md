# 🛡️ Insurance Claims Dashboard — Power BI

An interactive Power BI dashboard analyzing insurance policies and claims — covering premium revenue, claim outcomes, policy status, and customer feedback sentiment.

> This project isn't published on Power BI Service (cloud), so this repo includes the full `.pbix` file, the underlying data, and exported chart visuals so it can be reviewed without needing a live link.

---

## 🔍 Project Overview

- **Objective:** Analyze insurance policy and claims data to understand premium distribution across policy types, claim approval patterns, and risk by customer age group.
- **Tool:** Microsoft Power BI Desktop
- **Data:** 10,004 policy records (Jan 2023 – Dec 2024) across 5 policy types, plus 97 customer feedback comments with sentiment scoring on a separate page
- **Report Structure:** 2 pages — a main analytics page (13 visuals: slicers, KPI cards, ribbon/bar/line/donut charts, pivot table) and a customer feedback page with sentiment analysis (KPI card, donut chart, and an interactive Word Cloud visual)

---

## 🖼️ Dashboard Visuals

| Premium Amount by Policy Type | Claim Amount by Age Group |
|---|---|
| ![Premium by Policy Type](images/premium_by_policy_type.png) | ![Claims by Age Group](images/claim_by_age_group.png) |

| Claims by Status | Policy Status: Active vs Inactive |
|---|---|
| ![Claims by Status](images/claims_by_status.png) | ![Active vs Inactive](images/active_vs_inactive.png) |

| Feedback Sentiment Distribution | Feedback Word Cloud |
|---|---|
| ![Sentiment Distribution](images/sentiment_distribution.png) | ![Feedback Word Cloud](images/feedback_wordcloud.png) |

*(These charts were generated directly from the model's data table, matching the metrics used in the actual report visuals. For the live interactive report — slicers, KPI cards, pivot table, and the interactive Word Cloud visual — open the `.pbix` file in Power BI Desktop.)*

---

## 📈 Key Insights

- **Travel is the most common policy type** (4,148 of 10,004 policies, ~41.5%), followed by Health (2,000), Auto (1,595), Life (1,248), and Home (1,013) — but despite the volume, premium revenue is concentrated similarly: Travel alone contributes ₹24.78 Lakh of the ₹59.77 Lakh total premium collected (~41.5%).
- **Claim approval is a concern area:** of all claims, 43.5% were Rejected, 33.8% Settled, and 22.6% still Pending — meaning fewer than 1 in 3 filed claims have actually been paid out.
- **Adults and Elders drive the bulk of claim value** — Adults account for ₹87.71 Lakh and Elders ₹63.93 Lakh of total claim amounts, versus just ₹17.48 Lakh for Young Adults, suggesting age-based risk segmentation could refine premium pricing.
- **~71% of policies are Active** (7,094 of 10,004), with the remaining ~29% Inactive — worth monitoring as a retention/lapsation metric.
- **Gender split is almost perfectly even** (5,003 Male vs. 5,001 Female), so gender doesn't appear to be a differentiating factor in this dataset.
- **Total claim amount (₹1.69 Crore) exceeds total premium collected (₹59.77 Lakh)** — a loss ratio of ~2.83x. This is a notable pattern worth investigating further (e.g. whether claim amount reflects requested vs. approved payouts) rather than a immediately conclusive finding, since it depends on how "claim amount" is defined in the source data.
- **Customer feedback leans positive overall:** sentiment scoring across all 97 comments (see Sentiment Analysis section below) found 75 Positive, 10 Neutral, and 12 Negative comments, with an average sentiment score of 0.386 — recurring negative themes centered on customer service responsiveness and claims processing delays.

---

## 🛠️ Report Pages (as built in the .pbix)

- **Page 1 — Main Analytics (13 visuals):**
  - 3 slicers (for filtering by policy type / age group / status)
  - 3 KPI cards + 1 multi-row card (summary metrics)
  - Ribbon chart — *"No of Claim by Claim status"*
  - Bar chart — *"Premium Amount by Policy Type"*
  - Line chart — *"Claim Amount by Age Group"*
  - Donut chart — *"Count of Active/Inactive"*
  - Pivot table — detailed policy/claim breakdown
- **Page 2 — Customer Feedback & Sentiment:** a table of 97 customer feedback comments, a KPI card showing average sentiment score, a donut chart of Positive/Neutral/Negative sentiment split, and an interactive Word Cloud visual highlighting the most frequent terms in customer feedback

---

## 💬 Feedback Sentiment Analysis

Since this project doesn't have access to Power BI Copilot (a Premium/Pro-tier feature) or the ability to install the Word Cloud custom visual through the in-app marketplace, both were implemented independently and brought into the report:

1. **Sentiment scoring:** Instead of Copilot's built-in sentiment feature, each of the 97 feedback comments was scored using **VADER** (Valence Aware Dictionary and sEntiment Reasoner) — a free, open-source sentiment analysis library purpose-built for short, informal text like reviews and feedback. Each comment received a `SentimentScore` (-1 to +1) and a `SentimentCategory` (Positive / Neutral / Negative), then loaded into Power BI as a standard table.
2. **Word Cloud:** Microsoft's official Word Cloud custom visual (open-source, built from [microsoft/PowerBI-visuals-WordCloud](https://github.com/microsoft/PowerBI-visuals-WordCloud)) was manually imported via **Insert → Import a visual from a file**, since marketplace access wasn't available. It's bound to the `Feedback` column with stop words enabled to filter out filler terms.

**Results:** 75 Positive, 10 Neutral, 12 Negative comments (avg. score 0.386). Top recurring terms: *service, policy, satisfied, customer, process, claim* — visible both in the Word Cloud visual and the `top_keywords_bar.png` frequency chart included in this repo as a native-visual alternative.

*Note: lexicon-based sentiment scoring has known limitations on short, polite-complaint text (e.g. "need better explanations" can score mildly positive due to the word "better" outweighing the underlying complaint) — worth being able to speak to this limitation rather than treating the scores as ground truth.*

---

## ⚙️ Tech & Techniques Used

- **Data Source:** A single flat "public insurancedata" table (10,004 rows × 15 columns) — policy, customer, premium, coverage, and claim details combined
- **Visuals used:** Slicers, KPI cards, multi-row card, ribbon chart, bar chart, line chart, donut chart, pivot table, a data table with an action button, and the Word Cloud custom visual
- **Note on modeling:** This report is built directly on the flat table using Power BI's built-in implicit aggregations (no custom DAX measures or explicit relationships were defined on the main analytics page) — a good contrast to demonstrate alongside the Sales Analytics project, which uses a full star schema with explicit DAX measures and `USERELATIONSHIP()`.
- **External tooling:** Python (VADER sentiment analysis) was used outside Power BI to generate the sentiment scores, since Copilot wasn't available — a practical example of solving a tooling gap with an alternative free method rather than being blocked by it.

---

## 📁 Repository Structure

```
insurance-claims-dashboard/
├── README.md
├── dashboard/
│   └── Insurance_Claims_Dashboard.pbix    # Power BI source file
├── data/
│   ├── insurance_data.csv                 # 10,004 policy/claim records
│   ├── customer_feedback.csv              # 97 customer feedback comments (raw)
│   └── feedback_sentiment.csv             # feedback + SentimentScore + SentimentCategory
├── images/
│   ├── premium_by_policy_type.png
│   ├── claim_by_age_group.png
│   ├── claims_by_status.png
│   ├── active_vs_inactive.png
│   ├── sentiment_distribution.png
│   ├── feedback_wordcloud.png
│   └── top_keywords_bar.png
└── docs/
    ├── project_summary.md                 # 1-page write-up for recruiters
    └── sentiment_page_guide.md            # how the sentiment page was built without Copilot
```

---

## ▶️ How to View This Project

1. **Fastest:** View the chart images above or in the `images/` folder.
2. **Full interactive version:** Download `dashboard/Insurance_Claims_Dashboard.pbix` and open it in [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads) (free) to explore the slicers, KPI cards, pivot table, and the interactive sentiment/Word Cloud page.
3. **Data only:** The underlying tables are in `data/` if you want to explore or reuse the dataset.
4. **How the sentiment page was built:** see `docs/sentiment_page_guide.md` for the full free-tools walkthrough (VADER sentiment scoring + manually-imported Word Cloud visual).

---

## 👤 Author

**Goodluck Kumar (Hukum)**
[LinkedIn](http://linkedin.com/in/goodluck04) · [GitHub](http://github.com/goodluck04) · [Portfolio](https://cv-chi-bice.vercel.app)
