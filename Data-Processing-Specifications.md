# Data Processing Specifications (Tasks C.2 & C.3)

This section documents the technical specifications, requirements, and implemented solutions for the data processing pipeline phases of FinTech101 (Tasks C.2 and C.3).

---

## 1. Multi-Feature Data Preparation (Task C.2)

To move beyond the baseline's Close-only forecasting, the data ingestion pipeline incorporates multiple indicators.

### 1.1 Column Schema & MinMaxScaler Mapping
- **Open, High, Low, Close, Adj Close, Volume**: Captured from daily market logs.
- **Normalization Boundaries**: Each column is scaled independently to a specified range (typically `[0, 1]` or `[-1, 1]`) using standard MinMaxScaler mapping to prevent larger-magnitude features (e.g. Volume) from dominating network weight gradients.
- **Min/Max Memory**: The scaler variables are cached along with model checkpoints to allow correct inverse transformation of forecasts during testing.

### 1.2 Data Interpolation & Cleansing
- **NaN Handling**: Missing data points caused by market halts or API gaps are interpolated using forward-fill or linear interpolation rather than dropping rows, maintaining temporal continuity.
- **Data Range Truncation**: Truncates data strictly based on parameter bounds before formatting lookback sequences.

### 1.3 Train-Test Partitioning Strategies
We evaluate two data partition strategies:
1. **Chronological Splitting (Time-Series Split)**: Splits training and testing based on a sequential cut-off date (e.g. training on 2020-2023, testing on 2023-2024). This represents a real-world trading scenario.
2. **Random Shuffling & Splitting**: Shuffles and splits sequence indices randomly. While this yields high training stability, it introduces lookahead bias due to window overlaps.

---

## 2. Advanced Visualizations (Task C.3)

Visualizing model performance and dataset features is crucial for qualitative evaluation and pattern recognition.

### 2.1 Multi-Dimensional Charts
- **Daily Price Spreads**: Plots daily high/low envelopes against closing prices.
- **Trading Volume Integration**: Displays daily volume bars below the price chart with color-coded buying/selling pressure.

### 2.2 Candlestick Formatting
- **Standard Candlesticks**: Generates standard Open-High-Low-Close (OHLC) candlestick charts.
- **Image Processing Ready**: Exports visual charts to high-resolution PNG format (`results/`) to support advanced computer vision prediction pipelines (e.g., feeding candlestick images into a CNN model).
