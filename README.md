# 💹 FinSynGen: Synthetic Financial Data Generator using LLMs  

## 📌 Overview  
**FinSynGen** is a robust framework for generating **synthetic financial return data** using **Large Language Models (LLMs)**.  
It enables users to simulate realistic return sequences for **stocks, ETFs, and indexes**—useful for:  
- Stress testing  
- Monte Carlo simulations  
- Trading strategy backtesting  
- AI/ML model training  

This project integrates:  
- `yfinance` for **real data collection**  
- GPT-powered **synthetic generation**  
- A feedback loop to enforce **statistical realism** (volatility, skewness, kurtosis, KS-test)  

---

## 🔁 Workflow  
1. **Setup & Helper Functions**  
2. **Load Real Financial Data (2019–2024)**  
   - Tickers: AAPL, MSFT, AMZN, NVDA, QQQ, SPY, ^GSPC, etc.  
   - Daily OHLC, log returns, moving averages, volatility  
3. **Extract Return Segments** (windowed sampling)  
4. **Prompt Formatting** for LLM input  
5. **Generate Synthetic Log Returns**  
6. **Score Outputs** with statistical metrics  
7. **Reinforcement Prompting**  
   - Auto-correct sequences using KS-test, skewness, kurtosis  
8. **Monte Carlo Simulation**  
   - GBM with 1,000 paths over 60 days  
9. **Business Use Cases**  
   - Prompt-driven scenario modeling  
   - Stress testing synthetic portfolios  

---

## 📊 Statistical Metrics  
- Mean  
- Standard Deviation (Volatility)  
- Skewness  
- Kurtosis (Fat Tails)  
- Kolmogorov–Smirnov Test  

---

## 🛠️ Technologies Used  
- Python, Pandas, NumPy  
- yFinance (real asset data)  
- OpenAI GPT / Gemini (synthetic generation)  
- Matplotlib (visual diagnostics)  
- SciPy, Scikit-learn (validation & scoring)  

---

## 🧠 Prompt Example  
Generate synthetic log returns for a high-risk crypto asset
with extreme volatility and fat tails over a 60-day period.

---

## 📈 Use Cases  
- **Stress Testing**: Evaluate portfolios under extreme scenarios  
- **ML Model Training**: Bootstrap synthetic datasets  
- **Scenario Planning**: Simulate user-defined asset behaviors  
- **Compliance-Friendly Prototyping**: Work without sensitive records  

---

## 🚧 Limitations  
- ❗ LLMs may struggle with accurate **tail modeling**  
- 🔗 No **multivariate correlation** between assets (yet)  
- ♻️ Requires **iterative prompting** for best statistical fidelity  

---

## 🔮 Future Directions  
- 🧪 **GUI-based synthetic data lab** for interactive testing  
- 🏦 Fine-tuned financial LLMs (`FinGPT`, `FinBERT`) for domain accuracy  
- 📉 **Multivariate return generation** for portfolios  
- 🧵 **RAG pipelines** for context-aware prompt enrichment  

---

## 👥 Authors  
- **Charan Kumar Pathakamuri**  
- **Darren Dcunha**  

---

> 🚀 *Synthetic data complements real data—never replaces it. Use strategically to simulate risk and innovation in finance.*  

