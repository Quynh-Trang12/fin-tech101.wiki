# FinTech101 System Architecture

This page outlines the overall architectural design, modular file structure, and data processing pipeline of the FinTech101 Stock Price Prediction System.

---

## 1. Modularity & Repository Design Philosophy

Rather than keeping the baseline in a single long script, the system utilizes a flat, modular architecture in the `src/` directory. This aligns with production-ready standards while avoiding overengineering, allowing features to scale smoothly from Task C.1 to Task C.7:

* **Separation of Concerns**: Configuration settings, core calculations, training loops, and test metrics are separated into dedicated modules.
* **Reusable APIs**: Preprocessing logic and model creation functions are exported as reusable library functions.
* **Clean Root Directory**: All outputs (checkpoints, logs, data cache, result graphs, and CSVs) are routed to dedicated directories, keeping the workspace root organized.

---

## 2. Overall Pipeline Architecture

The prediction pipeline follows a linear data-flow architecture:

```text
  ┌─────────────┐       ┌─────────────┐       ┌──────────────┐
  │  yfinance   ├──────►│  Local CSV  ├──────►│ MinMaxScaler │
  │ Download API│       │    Cache    │       │ Normalization│
  └─────────────┘       └──────┬──────┘       └──────┬───────┘
                               │                     │
                               ▼                     ▼
  ┌─────────────┐       ┌─────────────┐       ┌──────────────┐
  │ Prediction  │◄──────┤ Stacked LSTM│◄──────┤ 60-Day Look  │
  │ Plot & CSV  │       │ Model Train │       │ back Windows │
  └─────────────┘       └─────────────┘       └──────────────┘
```

### Stage 1: Data Acquisition & Validation
- Standard market bar dimensions (`Open`, `High`, `Low`, `Close`, `Adj Close`, `Volume`) are fetched.
- The yfinance downloader validates the results and invokes the local cache fallback if the connection fails or is rate-limited.

### Stage 2: Normalization & Preprocessing
- Features are scaled to a `[0, 1]` range via a fitted `MinMaxScaler` computed on the training set:
  $$x_{\text{scaled}} = \frac{x - x_{\text{min}}}{x_{\text{max}} - x_{\text{min}}}$$
- Out-of-bounds inputs in the test set are tolerated. Missing inputs are interpolated or backfilled.

### Stage 3: Temporal Sequencing
- Continuous data series are restructured into lookback windows of $N$ days (default $N=50$ or $N=60$) to construct the feature tensor:
  $$\text{Input Shape} = (\text{Batch Size}, \text{Lookback Window}, \text{Number of Features})$$

### Stage 4: LSTM Model Architecture
- Construct stacked Long Short-Term Memory (LSTM) cells. Stacked architectures extract higher-level temporal patterns over time.
- Interleave Dropout layers to reduce overfitting.
- Conclude with a single Dense output node predicting the next-day price.

### Stage 5: Evaluation & Metrics Extraction
- Inverse-scales predicted outputs.
- Calculates regression metrics (MAE, RMSE, MAPE) and classification metrics (Directional Accuracy).
- Executes simulated trades and records results to `csv-results/` and graphs to `results/`.

---

## 3. Core Directory Layout

For a complete breakdown of folders, please refer to the main [README.md](file:///s:/COS30018-Intelligent-System/fin-tech101/README.md).
The flat script layout in the `src/` directory ensures files can import each other directly without complex package packaging, keeping it accessible for student execution.
