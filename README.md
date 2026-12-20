# S&P 500 · Next-day direction classifier

Can historical prices and volume help identify days when the S&P 500 will close higher? This notebook tests that question with a random forest and a chronological backtest over 1990–2021 data.

[**Run in Google Colab**](https://colab.research.google.com/github/pranav0606881/Snp-500-Prediction-Model/blob/main/STOCKSIDD.ipynb) · [Read the notebook on GitHub](STOCKSIDD.ipynb)

## Experiment

| Stage | Design |
| --- | --- |
| Target | 1 when the next trading day closes higher, 0 otherwise |
| Baseline | 100 trees using open, high, low, close and volume |
| Rolling features | Closing price relative to its moving average and counts of prior up days over 2, 5, 60, 250 and 1,000 sessions |
| Second model | 200 trees with a 0.60 threshold for predicting an up day |
| Evaluation | Train on the first 2,500 available observations, test on the next 250, then expand the training window and repeat |

## How to read the results

Precision measures how often the index rose on days the classifier predicted an increase. Check the number of positive predictions alongside precision. A higher threshold can leave very few predictions.

The longest rolling window removes early rows. Compare both models on the same dates before attributing a difference to the new features. The notebook evaluates direction only and does not simulate trading returns or costs.

## Run locally

```bash
git clone https://github.com/pranav0606881/Snp-500-Prediction-Model.git
cd Snp-500-Prediction-Model
python -m pip install notebook yfinance pandas matplotlib scikit-learn
python -m notebook STOCKSIDD.ipynb
```

Run the cells in order. The first cells fetch historical data from Yahoo Finance using yfinance and require network access.

## Contributing

A useful next experiment is to compare both models with an always-up baseline on identical test dates. Include the evaluation dates, precision and number of positive predictions in the pull request.

## License

[MIT](LICENSE)
