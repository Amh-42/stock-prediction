<div align="center">

<img src=".github/banner.svg" alt="Stock Trading Signals: A Streamlit app that simulates a breakout strategy" width="100%">

<h3>Upload a price CSV and see simulated buy and sell signals.</h3>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square" alt="Streamlit">
  <img src="https://img.shields.io/badge/type-experiment-lightgrey?style=flat-square" alt="type experiment">
</p>

</div>

---

A small experiment in trading strategy simulation. `app.py` takes a CSV with a `Close` column, marks a buy or sell signal when the price **breaks its recent rolling low or high**, simulates the trades from 10,000 starting capital and plots them.

> [!WARNING]
> Not financial advice and not a price predictor. No model is trained: the "Save Model" button writes an empty placeholder.

## Getting started

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Repository

```text
app.py             trading signal simulator
streamlit_app.py   separate model building demo (random forest)
req.py             strips version pins from requirements.txt
requirements.txt
```

<div align="center"><br><sub>Strategy simulation experiment</sub></div>
