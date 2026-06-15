# System Anomaly Detection & Root Cause Analysis

## Overview

This project demonstrates an AI-powered system monitoring pipeline that detects anomalies in system performance metrics and identifies potential root causes. Synthetic data is generated for metrics such as CPU usage, memory usage, network latency, disk I/O, and error rates.

## Features

* Synthetic system metrics generation
* Anomaly detection using Isolation Forest
* Root cause analysis using Z-Score statistics
* Anomaly prediction with Decision Tree Classifier
* Automated troubleshooting recommendations
* End-to-end incident simulation

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* SciPy
* Jupyter Notebook

## Workflow

```text
System Metrics
      ↓
Anomaly Detection
      ↓
Root Cause Analysis
      ↓
Prediction Model
      ↓
Solution Recommendation
```

## Installation

```bash
pip install pandas numpy scipy scikit-learn
```

## Usage

1. Open the notebook.
2. Run all cells sequentially.
3. Review detected anomalies, root causes, and recommendations.

## Example Output

```text
Anomaly Detected!

Root Cause:
network_latency

Recommendation:
Check network connectivity and bandwidth usage.
```

## Notes

* Uses synthetic data for demonstration purposes.
* The recommendation engine currently relies on predefined mappings.
* The `logging` package is part of Python's standard library and does not require installation.

## Author

**Haneef Ahmad**
AI/ML Engineer | IoT Developer | Full-Stack Developer
