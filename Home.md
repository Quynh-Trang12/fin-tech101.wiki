# Welcome to the FinTech101 Project Wiki

Welcome to the documentation wiki for **FinTech101**, a stock price prediction system developed for the course **COS30018 - Intelligent Systems (Option C)**. 

This wiki contains comprehensive documentation on system design, data pipelines, model architectures, environment setup, and weekly performance evaluation reports.

---

## 🧭 Navigation Portal

Use the links below to explore the project's documentation:

### ⚙️ Core Setup & Design
* **[Environment Setup](Environment-Setup.md)**: Virtual environment creation, package configurations, and API rate-limiting workarounds.
* **[System Architecture](System-Architecture.md)**: Structural design, data pipeline flows, and LSTM network topology.

### 📊 Technical Specifications
* **[Data Processing Specifications](Data-Processing-Specifications.md)**: Multi-feature preprocessing, data-splitting strategies, and visualizations (Tasks C.2 & C.3).
* **[Machine Learning Specifications](Machine-Learning-Specifications.md)**: Network types (RNN/GRU/FF), hyperparameter configurations, multivariate predictions, ensembles, and research extensions (Tasks C.4 to C.7).

### 📝 Academic Deliverables
* **[Weekly Reports Hub](Weekly-Reports.md)**: Index of all weekly reports submitted for grading.
* **[Task C.1 Submission Report](Task-C1-Report.md)**: Setup verification, baseline (v0.1) vs reference (P1) comparison, and analysis of the P1 MAE scaling bug.

---

## 🚀 Quick Start Guide

To get the prediction system running on your local machine:

### 1. Repository Setup
Clone your repository and navigate to the project directory:
```powershell
git clone <your-repo-url>
cd fin-tech101
```

### 2. Environment Activation & Installation
Create and activate a Python 3.12 virtual environment, then install dependencies:
```powershell
# Create environment
py -3.12 -m venv .venv

# Activate (PowerShell)
.\.venv\Scripts\Activate.ps1

# Install packages
pip install -r requirements.txt
```

### 3. Pipeline Verification
Run baseline `v0.1` and the refactored modular training/testing routines:
```powershell
# Run baseline univariate model
python src/v0.1/stock_prediction.py

# Train refactored modular multivariate model
python src/train.py

# Evaluate test metrics and run trading simulation
python src/test.py
```
Outputs, prediction charts, and saved model weights are located in the `results/` and `csv-results/` directories.
