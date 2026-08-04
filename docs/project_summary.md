# Project Summary — Insurance Claims Dashboard

**Type:** Personal / Portfolio Project
**Tool:** Power BI Desktop
**Dataset:** 10,004 insurance policy/claim records (Jan 2023 – Dec 2024) across 5 policy types, plus 97 customer feedback comments

## Problem
Insurance policy and claims data (premiums, coverage, claim status, customer demographics) needed a consolidated view to understand where claim rejections and pending claims were concentrated, and how premium revenue broke down by policy type and customer age group.

## Approach
1. Loaded a single flat table of 10,004 policy/claim records directly into Power BI (no complex relational model needed for this dataset).
2. Built a main analytics page with slicers (policy type, age group, status), KPI/summary cards, and 4 chart visuals: a ribbon chart for claim status counts, a bar chart for premium by policy type, a line chart for claim amount by age group, and a donut chart for active vs. inactive policies.
3. Added a pivot table for detailed row-level drill-down.
4. Built a second page combining a table of customer feedback comments with an action button, to pair qualitative sentiment with the quantitative claims data.

## Result / Key Findings
- Only ~34% of claims were actually Settled — 43.5% were Rejected and 22.6% remain Pending, highlighting claims processing as a potential bottleneck worth investigating.
- Travel policies are both the highest in volume (41.5% of all policies) and the highest premium contributor (~41.5% of total premium), showing volume and revenue are proportionally aligned for this policy type.
- Adults and Elders together account for the vast majority of total claim value (₹1.52 Cr of ₹1.69 Cr), while Young Adults account for a much smaller share — a natural segment for age-based premium adjustment.
- ~29% of policies are Inactive, which is worth tracking as a retention metric over time.

## Update: Feedback Sentiment Page
Added a sentiment analysis section to the feedback page without Power BI Copilot or marketplace access to the Word Cloud visual:
- Scored all 97 feedback comments using VADER (free, offline Python sentiment library) → 75 Positive, 10 Neutral, 12 Negative, avg. score 0.386.
- Manually imported Microsoft's official open-source Word Cloud custom visual (built directly from their GitHub source) instead of installing it through the in-app marketplace.
- Added a KPI card (average sentiment) and donut chart (sentiment split) driven by the new sentiment columns.

## What I'd Improve Next
- Add explicit DAX measures (e.g. claim approval rate, average settlement time) instead of relying purely on implicit aggregations, to make the model more reusable and interview-ready.
- Investigate the claim-amount-to-premium ratio further — clarify whether "claim amount" represents the amount requested or the amount actually paid out, since that materially changes the loss-ratio interpretation.
- Publish to Power BI Service once cloud access is available, to share a live interactive link.
