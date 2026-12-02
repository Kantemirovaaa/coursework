# Social Media Sentiment and Engagement

Python research coursework exploring sentiment and engagement in stock-related tweets. The notebook's original research framing concerns stock prices; the implemented targets primarily measure social media engagement. The results should therefore be read as engagement analysis, not evidence of stock-return prediction.

## Analysis pipeline

- Exploratory analysis and daily aggregation by ticker.
- Sentiment, tweet volume, engagement and lagged features.
- Regression and classification baselines with linear/logistic regression, random forests and gradient boosting.
- Optional XGBoost and LightGBM comparisons.
- LSTM and GRU sequence models.
- Statistical hypothesis tests and diagnostic checks.

## Files

| File | Purpose |
|---|---|
| `coursework_finance(kantemirova).ipynb` | Full analysis and saved outputs |
| `tweets_merged.csv` | Input tweet dataset |

## Inspect or run

Open the notebook to inspect its saved outputs. For a local run, keep the CSV in the working directory and install the notebook's imported libraries:

```bash
pip install jupyter pandas numpy matplotlib seaborn scikit-learn scipy statsmodels tensorflow
jupyter notebook "coursework_finance(kantemirova).ipynb"
```

XGBoost and LightGBM are optional dependencies used in additional comparison cells. This is an unpinned setup guide; a clean environment execution has not been verified.

## Interpretation and limitations

- Engagement is a proxy for attention, not stock returns, volatility or investment performance.
- The notebook uses training, validation and test subsets; chronological boundaries, ticker alignment and feature construction still need a dedicated leakage audit before relying on model comparisons.
- Sequence models and tabular models may evaluate different observations; their metrics need aligned test samples for a strict comparison.
- Statistical significance does not establish a causal effect. Repeated observations, multiple testing and small effect sizes require care.
- Dataset provenance and redistribution terms should be documented before extending the project.

## Portfolio context

Research coursework demonstrating an end-to-end analytical workflow and comparison of classical and neural models. Treat the current repository as research in progress, with the notebook as the primary artifact.
