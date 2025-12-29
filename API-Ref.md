**Title:** API Reference

```markdown
# API Documentation

## `src.config.Settings`
A Pydantic `BaseSettings` model that validates environment variables.
* `TICKER` (str): Yahoo Finance ticker symbol.
* `LOOKBACK_WINDOW` (int): Number of days the model "sees" at once (Default: 60).
* `FORECAST_HORIZON_YEARS` (int): Duration of the projection.

## `src.engine.ForecastEngine`
The central orchestrator class for training and inference.

### `train(X, y, input_dim)`
Initializes the Transformer and runs the training loop.
* **X:** Input tensor of shape `(Batch, Seq_Len, Features)`
* **y:** Target tensor of shape `(Batch, 1)`
* **input_dim:** Integer representing the number of features (Close + Indicators).

### `predict_future(df_history, scaler, days)`
Performs the autoregressive loop.
* **df_history:** Pandas DataFrame containing full historical prices (needed for indicator calculation).
* **scaler:** The fitted `MinMaxScaler` object used during training.
* **days:** Integer, number of steps to forecast.
* **Returns:** A tuple of `(predictions_list, date_index)`.

## `src.feature_engine.FeatureEngine`
Static utility class for consistent math.

### `add_technical_indicators(df)`
* **df:** Raw dataframe with a 'Close' column.
* **Returns:** DataFrame with added `RSI`, `MACD`, `BB_Width`, and `Returns`.