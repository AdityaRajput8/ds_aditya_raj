# Crypto Sentiment vs. Performance Analysis
**Author:** Aditya Raj
**Role:** Data Science Candidate

## 📌 Project Overview
This project analyzes 15,000+ trades to determine if the **Crypto Fear & Greed Index** can predict trading success. The goal was to identify hidden signals that could improve algorithm profitability.

## 📂 Repository Structure
* **`csv_files/`**: Contains raw datasets (cleaned & merged).
* **`outputs/`**:
    * `sentiment_analysis_charts.png`: Visualizing Volume & PnL trends.
    * `win_rate_signal.png`: The "Hidden Trend" analysis.
* **`notebook_1.ipynb`**: Complete Python analysis pipeline (Pandas/Seaborn).
* **`ds_report.pdf`**: Final executive summary and strategic recommendations.

## 🚀 Key Findings (The "Alpha")
1. **The "Fear" Trap:** Traders bet the most money during Fear periods but suffer the lowest Win Rate (37%).
2. **Momentum Wins:** The highest profitability and consistency (46.5% Win Rate) occur during **Extreme Greed**.
3. **Strategy:** Algorithms should prioritize **Trend Following** over Mean Reversion in this market regime.

## 🛠️ How to Run
1. Open `notebook_1.ipynb` in Google Colab.
2. The code automatically pulls data from the `csv_files/` directory.
3. Run all cells to reproduce the insights.