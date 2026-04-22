# 📊 Trader Performance vs Market Sentiment Analysis

## 📌 Overview
This project analyzes how market sentiment (Fear vs Greed) affects trader performance and behavior using real trading data. The goal is to derive actionable insights for better trading strategies.

---

## ⚙️ Setup & How to Run

1. Open `analysis.ipynb` in Google Colab or Jupyter Notebook  
2. Upload both datasets:
   - fear_greed_index.csv
   - historical_data.csv  
3. Run all cells step-by-step  
4. View outputs (charts + tables)

---

## 🧪 Methodology

- Cleaned datasets (no missing values or duplicates)
- Converted timestamps and aligned data at daily level
- Merged sentiment and trading datasets
- Created key metrics:
  - Daily PnL per trader
  - Win rate
  - Trade frequency
  - Average trade size
  - Long/Short ratio
- Performed segmentation:
  - Frequent vs Infrequent traders
  - Consistent vs Inconsistent traders
  - High vs Low trade size groups

---

## 📊 Key Insights

1. **Higher performance during Greed periods**  
   Traders show higher average PnL and win rates during Greed days, indicating better market conditions and confidence.

2. **Behavior changes based on sentiment**  
   - Greed → Higher trading activity and larger position sizes  
   - Fear → Reduced trading and cautious behavior  

3. **Frequent and consistent traders perform better**  
   Frequent traders and those with higher win consistency achieve better profitability compared to others.

---

## 💡 Strategy Recommendations

1. **Reduce risk during Fear periods**  
   Lower position sizes and avoid aggressive trades to minimize losses.

2. **Increase activity during Greed periods**  
   Take advantage of strong trends by increasing trade frequency and optimizing position sizes.

---

## 📊 Outputs

Charts available in `/outputs`:
- PnL vs Sentiment  
- Win Rate vs Sentiment  
- Trade Count  
- Trade Size  
- Trader Segmentation  

---

## ✅ Conclusion

Market sentiment has a strong impact on trader behavior and performance. Adapting strategies based on sentiment can significantly improve profitability and risk management.

---

## 👤 Author
Harini
