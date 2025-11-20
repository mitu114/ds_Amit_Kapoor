# Trader Behavior & Market Sentiment Analysis
**Candidate:** Amit Kapoor

## Project Overview
This project analyzes the relationship between Bitcoin Market Sentiment (Fear & Greed Index) and historical trader performance. The goal was to identify patterns that can improve algorithmic trading strategies.

## Key Findings
1.  **Performance Drop in Fear:** Traders consistently lose money (Avg PnL -$23.26) during "Extreme Fear" phases.
2.  **Risk Appetite:** Traders are surprisingly conservative during "Extreme Fear," using the lowest trade sizes ($349), yet they still incur the highest losses.
3.  **The "Safe Zone":** The largest positions ($7,234+) are taken during "Neutral" sentiment, indicating traders prefer stability over volatility.

## Repository Structure
* `notebook_1.ipynb`: Google Colab notebook containing all data merging and analysis code.
* `ds_report.pdf`: Executive summary of insights and charts.
* `csv_files/`: Contains the cleaned datasets used.
* `outputs/`: Generated charts (PnL distributions and Risk analysis).

## How to Run
1.  Open `notebook_1.ipynb` in Google Colab.
2.  Ensure the `csv_files/` folder is uploaded to your session.
3.  Run all cells to reproduce the analysis.
