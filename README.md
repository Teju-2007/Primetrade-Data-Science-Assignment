# Trader Performance vs Market Sentiment Analysis
**Company:** Primetrade.ai Internship Assignment (Round 0)
**Author:** Tejaveni Chillapalli (Teju)

## 📊 Key Insights
1. **The Greed Effect:** Win rates peak at ~49% during 'Extreme Greed' periods, suggesting traders perform best in high-momentum markets.
2. **The Fear Volume Paradox:** Market 'Fear' generates the highest trade volume (over 133k trades), indicating high volatility and panic-driven activity, yet lower win rates compared to Greed.
3. **Frequent Trader Dominance:** Segmenting users by trade count revealed that 'Frequent Traders' (>10 trades) account for significant profitability, averaging a PnL of 319,539.

## 🛠️ Methodology
- **Data Cleaning:** Handled missing values and synchronized timestamps between Sentiment and Trade datasets.
- **Feature Engineering:** Created 'Win' indicators and 'Trader Segments'.
- **Visualization:** Used Seaborn/Matplotlib to map Win Rates against Market Sentiment.

## 🚀 Actionable Strategies
- **Dynamic Sizing:** Increase position sizes during 'Greed' phases to capitalize on higher win probabilities.
- **Volatility Filter:** Implement a frequency cap during 'Fear' phases to reduce over-trading in low-win-rate environments.