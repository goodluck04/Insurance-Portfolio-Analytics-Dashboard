# Feedback Sentiment Page — Build Guide (No Copilot, No Word Cloud Visual Required)

This replicates what Power BI Copilot + the Word Cloud custom visual would normally give you, using free tools instead. Everything here was generated from your **actual 97 feedback comments** in the `Sheet1` table of your `.pbix`.

---

## Part 1 — Sentiment Score Table (replaces Copilot)

Copilot's sentiment feature just runs a sentiment model over text and returns a score/label — you can do the same thing for free with a Python sentiment library (VADER), which is specifically built for short, informal text like customer feedback.

### What was generated
`data/feedback_sentiment.csv` — your original 97 rows, now with two new columns:
- **SentimentScore**: a number from -1 (very negative) to +1 (very positive)
- **SentimentCategory**: Positive / Neutral / Negative (Positive if score ≥ 0.05, Negative if ≤ -0.05, else Neutral)

### Real results from your data
- 75 Positive, 10 Neutral, 12 Negative (out of 97)
- Average sentiment score: **0.386** (leans positive overall)
- Clear negative examples correctly caught: *"Customer service was rude and unhelpful"* (-0.459), *"Had to follow up multiple times for claim status, frustrating"* (-0.440)

### ⚠️ One honest caveat
A few polite-complaint comments (e.g. *"Policy options are confusing, need better explanations"*) scored mildly positive because words like "better" outweigh "confusing" in the lexicon. This is a known limitation of lexicon-based sentiment tools on short text — worth mentioning if asked in an interview, since it shows you understand the model's limits rather than treating it as ground truth.

### How to bring this into Power BI (no Copilot needed)
1. Open your `.pbix` in Power BI Desktop.
2. **Home → Get Data → Text/CSV** → select `feedback_sentiment.csv`.
3. Load it as a new table (it will sit alongside `Sheet1` — you can keep both, or replace `Sheet1`'s source with this file going forward).
4. Now build native visuals directly from `SentimentCategory` and `SentimentScore`:
   - **KPI card**: `AVERAGE(SentimentScore)` → "Overall Sentiment Score"
   - **Donut/pie chart**: Count of `SentimentCategory` → Positive/Neutral/Negative split
   - **Table**: `Customer Name`, `Feedback`, `SentimentScore`, `SentimentCategory` sorted by score ascending, to surface the most negative feedback first

*(If you ever do get Copilot access later, you can regenerate this the "official" way — but the output your report needs is identical either way: a Score + Category column.)*

---

## Part 2 — Word Cloud Alternative (replaces the custom visual)

You have two good options, both using **zero add-ons**:

### Option A — Static image (closest visual match to a word cloud)
`images/feedback_wordcloud.png` was generated from your actual feedback text, styled in your dashboard's navy/blue palette.

**To add it to your report:**
1. In Power BI Desktop: **Insert → Image**.
2. Browse to `feedback_wordcloud.png` and drop it onto your feedback page.
3. Resize/position it like any visual.

Downside: it's static — it won't filter/update when someone clicks a slicer. Good enough for a portfolio screenshot, since the underlying insight (what customers talk about most) doesn't change with filtering anyway.

### Option B — Top Keywords bar chart (fully native, interactive, arguably stronger for an interview)
`images/top_keywords_bar.png` shows the same information as a word cloud, but as a proper bar chart — which is also more analytically honest, since word clouds are actually considered a weak visualization type (size ≠ precise value, hard to compare words accurately). This is a good one to be able to defend if asked "why not a word cloud?" in an interview.

**To rebuild this natively and interactively in Power BI (recommended):**
1. Add a calculated column or use Power Query to split `Feedback` into individual words (Power Query → **Transform → Split Column → By Delimiter → Space**, then **Unpivot** the resulting columns).
2. Filter out short/common words (the, and, was, etc.) using a Filter Rows step.
3. Build a **Bar Chart** visual: Axis = Word, Values = Count of Word.
4. This version will actually respond to slicers/filters, unlike a static image.

Real top keywords from your data (for reference): **service (22), policy (21), satisfied (15), customer (13), process (12), claim (9), options (9), great (9), long (9), coverage (9)**.

---

## Suggested Feedback Page Layout

| Element | Visual | Source |
|---|---|---|
| Overall Sentiment | KPI Card | `AVERAGE(SentimentScore)` |
| Sentiment Split | Donut Chart | Count of `SentimentCategory` |
| What customers talk about | Bar Chart (Option B) or Image (Option A) | Word frequency |
| Most negative feedback | Table, sorted ascending by score | `feedback_sentiment.csv` |
| Raw feedback browser | Table (your existing Page 2 table) | `Sheet1` / `feedback_sentiment.csv` |
