# Battery Lifespan Prediction Using Partial Charge–Discharge Curves

This project focuses on **predicting lithium-ion battery capacity degradation** using partial charge and discharge curves. The goal is to estimate battery lifespan and remaining capacity from incomplete cycling data, enabling earlier and more efficient health assessment.

The implementation emphasizes data preprocessing, feature extraction from electrochemical curves, and predictive modeling, supported by visualization and structured modular design.

---

## Project Objectives

- Predict battery capacity using **partial charge–discharge data**
- Reduce reliance on full lifecycle measurements
- Enable early-stage battery health estimation
- Provide a reproducible pipeline for battery degradation analysis

---

## Methodology Overview

### 1. Data Processing
- Battery charge and discharge cycles are extracted from `.mat` files
- Cycles are separated into charge and discharge curves
- Curves are cleaned, aligned, and sorted for consistency

### 2. Feature Preparation
- Partial discharge curves are selected to reduce computational cost
- Curve segments are used as inputs for capacity prediction
- Data sampling strategies are applied to create training subsets

### 3. Capacity Prediction
- A regression-based approach estimates battery capacity
- Predictions are generated using historical charge–discharge behavior
- Results are evaluated against known capacity degradation trends

### 4. Visualization
- Capacity prediction results are visualized for analysis
- Generated plots help assess prediction accuracy and degradation patterns

---

## Repository Structure

```text
Battery_Lifespan_Prediction/
├── main.py                 # Entry point for data processing and prediction
├── import_data.py          # Data loading utilities
├── sort_data.py            # Charge–discharge curve extraction and preprocessing
├── predict_capacity.py     # Capacity prediction logic
├── plot.png                # Visualization of prediction results
├── README.md               # Project documentation
├── __init__.py
