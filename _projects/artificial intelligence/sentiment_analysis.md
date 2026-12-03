---
layout: page
title: Sentiment Analysis for Stock Market Trend Prediction
description: >
  <u><b>Sentiment Pipeline Developer</b></u> <br/>
  Team research project testing whether social media sentiment helps predict stock direction and volatility. <br/>
  <i>August 2026 - December 2026</i>
img:
importance: 1
category: artificial intelligence
related_publications: false
---

A graduate team research project (seven members) studying whether social media sentiment improves stock prediction over price data alone, at 1-, 5-, and 20-trading-day horizons. I built the sentiment side of the study: scoring text with FinBERT, turning it into leakage-safe daily signals aligned to the trading calendar, and training sentiment-only models for two tasks, stock **direction** (up or down) and **volatility** (how much a stock moves). My predictions also fed the team's combined price + sentiment models.

## Data

- **Midterm:** 80,793 tweets about 25 stocks (Kaggle, September 2021 – September 2022)
- **Final:** about 3.2 million Reddit posts and comments, collected by the team, covering January 2021 – October 2026
- **Daily prices** from yfinance for the same period
- Modeling used 10 heavily discussed tickers: TSLA, TSM, AAPL, AMZN, MSFT, PG, NIO, META, AMD, and NFLX

## My role

I owned the **sentiment pipeline** and the **sentiment-only models** end to end.

- **FinBERT scoring.** Cleaned the tweets (URLs, @mentions, HTML entities) and scored them in batches with FinBERT (`ProsusAI/finbert`), producing positive, negative, and neutral probabilities plus a signed score (positive − negative).
- **Leakage-safe daily aggregation.** Mapped each post to the first trading day it could actually influence, using the 4 PM ET close and the real trading calendar (daylight saving and market holidays included). Aggregated to one row per stock per trading day, with no-post days handled explicitly.
- **Sentiment direction model.** Features were daily signed sentiment, its 5- and 20-day trailing averages, and log post volume. Compared logistic regression, ridge, random forest, and an MLP against simple baselines, reusing the team's labels and chronological train/validation/test split (with 20-trading-day gaps to prevent label leakage) so every model was evaluated on identical examples.
- **Moving to six years of Reddit data.** Rebuilt the model to run on the team's Reddit dataset and the extended price history, with an equal-thirds chronological split and a no-posts indicator for sparsely discussed stocks. I excluded upvote and comment counts, since they were collected after posting and would leak future information.
- **Sentiment volatility model.** Built a sentiment-only model predicting log realized volatility, with sentiment, posting-volume, and abnormal-volume features, the same tuning and overfitting rules as the rest of the project, and block-bootstrap confidence intervals.
- **Hand-off to the fusion models.** Exported per-example validation and test predictions in a shared format that the teammates building the combined models used for fusion.
- **Evaluation rigor.** Found that the midterm test period was a falling market: only 19–38% of examples went up, so always guessing "down" scored 62–81% accuracy. I pushed the team to report balanced accuracy and Brier score consistently across every section.

## Team contributions

Co-authored by the team, not my individual work:

- **Price-only models** for direction and volatility: eight model types including GRU and LSTM, selected by validation R² with an overfitting check
- **Combined models:** weighted probability blending, logistic stacking, feature-level fusion, and a two-branch GRU + MLP network
- **Data collection:** the Reddit scrape, news headlines, and the extended price history

## Results

- **Direction was unpredictable from sentiment.** Test balanced accuracy stayed around 50% on both the one-year tweet data and the six-year Reddit data. On Reddit, about half of the test examples went up, so this was not an artifact of an imbalanced test period.

<div class="row justify-content-center">
    <div class="col-sm-12 col-md-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/sentiment/direction_bal_acc.png" title="Sentiment direction results" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Test balanced accuracy of the sentiment direction models on six years of Reddit data. Every model sits at the 50% coin-flip line.
</div>

- **Sentiment predicted volatility, but only by identifying the stock.** The sentiment volatility models reached test R² of 0.04, 0.14, and 0.30 at the three horizons, but did worse than simply predicting each stock's own average volatility.

<div class="row justify-content-center">
    <div class="col-sm-12 col-md-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/sentiment/volatility_r2.png" title="Sentiment volatility results" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Test R² of the sentiment volatility models, with 95% confidence intervals. "Sentiment + stock level" uses sentiment to predict only the deviation from each stock's average.
</div>

- **No timing information.** When the model started from each stock's average and used sentiment only to predict deviations from it, it matched the baseline almost exactly. Heavily discussed stocks such as TSLA, AMD, and NIO are also the most volatile, so sentiment mostly told the model which stock it was looking at, not when it would move.

<div class="row justify-content-center">
    <div class="col-sm-12 col-md-8 mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/sentiment/posts_vs_volatility.png" title="Reddit posting volume versus volatility" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Average Reddit posts per day versus annualized volatility for each stock, 2021–2026 (r = 0.71).
</div>

- **Takeaway: a careful negative result.** Across two tasks, two data sources, and six years of data, social media sentiment added no forward-looking information beyond what was already known, and naive accuracy would have overstated every model.

## Tech stack

Python, PyTorch, Hugging Face Transformers (FinBERT), scikit-learn, pandas, NumPy, yfinance, Git/GitHub

**Skills:** NLP and transformer inference at scale · time-series data engineering · preventing look-ahead bias and leakage · evaluation under class imbalance · regression and uncertainty estimation · cross-team interfaces in a shared ML pipeline
