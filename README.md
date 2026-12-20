# Market Sentiment and Trader Behaviour

An exploratory data analysis project examining whether broad crypto-market sentiment (Fear and Greed) is associated with trader behaviour and trading outcomes.

The notebook combines individual trade records with a daily sentiment index, then compares trade size, win rate, gross and net PnL, trading direction, and daily correlations across sentiment categories.

## Research questions

- Does average trade size differ across Fear and Greed sentiment categories?
- Do win rates and average net PnL vary with market sentiment?
- Does the buy/sell mix change across sentiment categories?
- Is the daily sentiment score correlated with daily average or total net PnL?
- How do outliers and trading fees affect interpretation?

## Notebook

Open **[Market_Sentiment_Trader_Behaviour_Colab.ipynb](Market_Sentiment_Trader_Behaviour_Colab.ipynb)** in Google Colab or Jupyter.

The notebook is organised as a step-by-step analysis:
1. Install and import Python libraries.
2. Load the public trade-history and Fear and Greed datasets.
3. Inspect columns and clean dates/numeric fields.
4. Join each trade to the sentiment recorded for the same date.
5. Calculate gross PnL, fees, net PnL and win rate.
6. Compare trade counts, trade size, profitability and buy/sell proportions across sentiment groups.
7. Visualise PnL distributions and compute daily correlations.
8. Generate observations and discuss limitations.

## Run in Google Colab

1. Open the notebook in GitHub.
2. Select **Open in Colab** (or upload the notebook to [Google Colab](https://colab.research.google.com/)).
3. Choose **Runtime → Run all**.
4. Allow the notebook to download the public datasets from the source URLs in the data-loading cell.

## Libraries

- Python 3
- pandas
- NumPy
- Matplotlib

The first code cell installs the required libraries in Colab.

## Data sources

The notebook downloads the following files from the public [Trader-Sentiment-Analysis dataset repository](https://github.com/hiralsarkar/Trader-Sentiment-Analysis):

- `data/historical_data.csv.gz` — individual trading records.
- `data/fear_greed_index.csv` — daily Fear and Greed observations.

The notebook does not redistribute the source datasets. It loads them directly from their public source when executed. Please review the original dataset repository for its licensing and attribution terms before reusing the data.

## Metrics and methodology

- **Trade size:** USD value of an individual trade.
- **Gross PnL:** the recorded `Closed PnL`.
- **Fees:** recorded trading fee.
- **Net PnL:** `Closed PnL - Fee`.
- **Win rate:** percentage of trades with positive `Closed PnL`.
- **Daily correlation:** Pearson correlation between the daily sentiment score and daily average or total net PnL.

The PnL distribution chart trims the visualised range to the 1st–99th percentile for readability; the underlying dataset is not filtered for this chart.

## Important limitations

- This is descriptive, observational analysis. Correlation does not establish causation.
- The sentiment index is a broad market measure and may not reflect an individual trader's sentiment.
- Different accounts, strategies, coins, position sizes and market conditions may influence outcomes.
- Mean PnL can be affected by outliers; medians and distributions are also useful.
- The net PnL calculation subtracts the recorded fee only. Other costs or funding payments may not be included.
- Daily total PnL is affected by the number of trades made on each day.

This project is for learning and analytical demonstration. It is not a trading strategy, investment recommendation, or prediction of future returns.

## Author

**Aditya Sharma**  
[GitHub](https://github.com/aditya-sharma10) · [LinkedIn](https://www.linkedin.com/in/aditya-sharm01/) · [Email](mailto:adityawasfound07@gmail.com)
