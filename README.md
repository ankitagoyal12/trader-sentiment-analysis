# 📊 Trader Performance vs Market Sentiment Analysis

## 👩‍💻 Author
Ankita Goyal

---

## 📌 Project Overview
This project analyzes how **market sentiment (Fear vs Greed)** affects trader behavior and performance.

The goal is to find patterns that can help improve trading strategies.

---

## 📂 Datasets Used

1. **Bitcoin Market Sentiment Dataset**
   - Columns: Date, Classification (Fear / Greed)

2. **Trader Data (Hyperliquid)**
   - Includes: Account, Execution Price, Size, Side, Closed PnL, Timestamp, etc.

---

## ⚙️ Steps Performed

### 1. Data Cleaning
- Checked missing values and duplicates
- Converted timestamps to proper date format
- Aligned both datasets on common dates

---

### 2. Feature Engineering
Created important metrics:
- Daily PnL per trader
- Win rate
- Number of trades per day
- Market sentiment classification

---

### 3. Analysis

### 🔍 Key Questions Answered:
- Does performance change in Fear vs Greed?
- Do traders behave differently based on sentiment?

---

## 📈 Insights

1. Traders have **higher win rates during Greed and Extreme Greed**, showing better consistency in positive markets.

2. **Fear conditions show higher average PnL**, meaning traders make bigger profits but less frequently.

3. **Trading activity increases during Greed**, indicating higher confidence and participation.

---

## 💡 Strategy Recommendations

1. During **Fear markets**:
   - Trade carefully but aim for bigger opportunities  
   - Focus on quality over quantity  

2. During **Greed markets**:
   - Increase trading frequency  
   - Use smaller, consistent trades  

---

## 🛠️ Tools Used
- Python
- Pandas
- Matplotlib

---

## ▶️ How to Run

1. Open the notebook in **Google Colab**
2. Upload datasets
3. Run all cells step-by-step

---

## 📊 Output
- Cleaned dataset
- Charts comparing sentiment vs performance
- Insights and strategy recommendations

---

## 🚀 Conclusion
Market sentiment has a clear impact on trader behavior.  
Understanding this can help traders make smarter and more strategic decisions.
