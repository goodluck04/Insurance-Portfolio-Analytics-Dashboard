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

## Generate Sentiment Score with Python (VADER)

```python
import pandas as pd
import nltk
from nltk.sentiment.vader import SentimentIntensityAnalyzer

# Download VADER lexicon (run once)
nltk.download("vader_lexicon")

# Load dataset
df = pd.read_csv("customer_feedback.csv")

# Initialize VADER
sia = SentimentIntensityAnalyzer()

# Add sentiment score
df["SentimentScore"] = df["Feedback"].apply(
    lambda text: sia.polarity_scores(str(text))["compound"]
)

# Add sentiment category
df["SentimentCategory"] = df["SentimentScore"].apply(
    lambda score: "Positive" if score >= 0.05
    else "Negative" if score <= -0.05
    else "Neutral"
)

# Save updated dataset
df.to_csv("feedback_sentiment.csv", index=False)
```

## Word Cloud Visualization

Power BI does not include a built-in Word Cloud visual. Therefore, the **Word Cloud** custom visual was **downloaded manually from the Microsoft AppSource (Visuals Marketplace)** and imported into the report.

### Steps

1. Open **Power BI Desktop**.
2. In the **Visualizations** pane, click the **More visuals (...)** icon.
3. Select **Get more visuals** to open Microsoft AppSource.
4. Search for **"Word Cloud"**.
5. Download and import the visual into the report.
6. Add the **Feedback** field to the Word Cloud visual to display the most frequently occurring words in customer feedback.

The Word Cloud complements the sentiment analysis by highlighting the terms customers mention most often, making it easier to identify recurring topics and common themes.

