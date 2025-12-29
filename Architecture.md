# System Architecture

The engine is composed of three distinct layers: Data Ingestion, Feature Engineering, and the Model Core.

## 1. Data Ingestion Layer (`data_loader.py`)
* **Source:** Uses `yfinance` to pull Adjusted Close data.
* **Resilience:** Implements retry logic with exponential backoff for network stability.
* **Validation:** Basic schema validation ensures no missing ticks or corrupted frames before processing.

## 2. Feature Engineering Layer (`feature_engine.py`)
We use a **Dynamic Recalculation** strategy to handle autoregressive drift.

### The Problem with Static Indicators
In a standard model, you might calculate RSI for the whole dataset at once. However, when forecasting 5 years out, the price at `t+100` depends on the RSI at `t+99`. If we don't recalculate the RSI based on our *predicted* price at `t+99`, the model loses mathematical coherence.

### Our Solution
During inference, every predicted price point is appended to a running history buffer, and **all** indicators are recalculated on-the-fly.

**Alpha Factors Used:**
| Indicator | Purpose | Library |
| :--- | :--- | :--- |
| **MACD** | Trend following & momentum | `ta.trend` |
| **RSI** | Overbought/Oversold conditions | `ta.momentum` |
| **Bollinger Band Width** | Volatility measurement | `ta.volatility` |
| **Log Returns** | Stationarity & Normalization | `numpy` |

## 3. The Model Core (`model.py`)
We utilize a **Transformer Encoder** structure:
* **Embedding Layer:** Projects 5 input features into a `D_MODEL` (128) dimensional vector space.
* **Positional Encoding:** Adds sine/cosine waves to vectors to retain time-order information (since Transformers are permutation invariant).
* **Self-Attention:** A 4-Head attention mechanism weighs the importance of different past market events (e.g., learning that high volatility often precedes a reversal).