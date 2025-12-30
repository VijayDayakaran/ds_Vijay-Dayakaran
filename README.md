# Trader Behavior vs Market Sentiment Analysis

## Objective
The objective of this project is to analyze how trading behavior — including profitability, risk, and trade volume — aligns or diverges from overall market sentiment (Fear vs Greed).  
The analysis also aims to uncover hidden behavioral patterns and signals that can inform smarter trading strategies.

---

## Datasets Used

### 1. Bitcoin Market Sentiment (Fear & Greed Index)
**Columns used:**
- `date`
- `classification` (Fear, Extreme Fear, Neutral, Greed, Extreme Greed)

**Purpose:**
- Represents overall market psychology on a daily basis

**Note:**
- The raw dataset is **not included in this repository** due to large file size.
- It can be accessed from Kaggle using the link below:
  https://www.kaggle.com/datasets/shambhosatishnangsre/bitcoin-market-sentiment-dataset

---

### 2. Historical Trader Data (Hyperliquid)
**Columns used:**
- `Closed PnL`
- `Size USD`
- `Timestamp`

**Purpose:**
- Represents actual trader behavior and trade outcomes

**Note:**
- The raw dataset is **not included in this repository** due to large file size.
- It can be accessed from Kaggle using the link below:
  https://www.kaggle.com/datasets/shambhosatishnangsre/historical-trader-data

---

## Methodology
1. Cleaned and standardized both datasets
2. Converted trade timestamps to calendar dates
3. Merged trader data with sentiment data using the date
4. Analyzed behavior across sentiment regimes:
   - Profitability
   - Trade volume
   - Risk and volatility
   - Risk-adjusted performance
   - Extreme loss behavior
5. Derived behavioral insights and trading implications

All analysis was performed in **Google Colab**.

---


## Notebook Access
- Google Colab Notebook:  
  **https://colab.research.google.com/drive/1JjNCwEOsb3S5WrXFAQJ59Ve-mDarFzT1?usp=sharing**

---

## Key Insights
- Greed-driven markets encourage larger trade sizes but reduce risk-adjusted returns
- Fear regimes exhibit lower volume but more stable profitability
- PnL volatility increases significantly during Greed phases
- Extreme losses cluster disproportionately in optimistic sentiment regimes

---

## Notes
- Explicit leverage data was not available; trade size and PnL volatility were used as risk proxies
- Sentiment data is daily, while trades are intra-day
- The analysis is descriptive and focuses on behavioral insights

---

## Author
Vijay Dayakaran
