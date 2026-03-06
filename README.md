# Big 7 Quant Trading Models

This project explores simple quantitative investment strategies using the **Big 7 technology companies**:

- Apple (AAPL)
- Microsoft (MSFT)
- Amazon (AMZN)
- Alphabet (GOOGL)
- Meta (META)
- Nvidia (NVDA)
- Tesla (TSLA)

The data is downloaded using **Python**, **pandas**, and **yfinance**, and the strategies are visualized with **matplotlib**.

---

# Strategies Tested

## 1. Buy & Hold (Benchmark)
A simple benchmark strategy where we invest equally in all Big 7 companies and hold the portfolio through time.

---

## 2. Momentum Strategy
We tested a strategy where we invest in companies that increased in the previous year.

Idea:
Stocks that go up may continue going up.

Result:
This strategy did **not consistently outperform** the buy-and-hold portfolio.

---

## 3. Equal Weight vs Market Cap Weight
We compared:

- Equal weighting (same investment in each stock)
- Market-cap weighting (larger companies get larger weights)

Result:
The difference was relatively small, and neither strategy consistently dominated.

---

## 4. Top 3 Momentum
Each year we invest in the **three stocks with the highest return in the previous year**.

Idea:
Momentum investing across multiple winners.

Result:
This strategy also did **not consistently outperform** the benchmark.

---

## 5. Smallest Company Strategy
In this model we invest each year in the **Big 7 company with the smallest market capitalization**.

Idea:
Smaller firms may grow faster than already large companies.

Result:
This strategy **significantly outperformed the buy-and-hold portfolio** in the sample period.

This result is related to the well-known **"size effect"** in finance, where smaller companies sometimes generate higher returns than large companies.

---

# Tools Used

- Python
- pandas
- yfinance
- matplotlib

---

# Goal of the Project

The goal of this project is to explore whether **simple rule-based investment strategies** can outperform a basic diversified portfolio of the largest technology companies.
