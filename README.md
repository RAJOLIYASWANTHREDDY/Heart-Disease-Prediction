# Heart Disease Prediction

This project aims to predict the likelihood of heart disease in patients using machine learning models. Accurate prediction can help in early diagnosis and intervention, potentially saving lives.

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Installation](#installation)
- [Usage](#usage)
- [Model Details](#model-details)
- [Results](#results)
- [Contributing](#contributing)
- [License](#license)

## Overview

Cardiovascular diseases are a leading cause of death worldwide. Predicting heart disease risk using patient data and machine learning can improve clinical decision-making and patient outcomes.

This repository contains code for data preprocessing, model training, evaluation, and prediction. Common algorithms used include Logistic Regression, Random Forest, and Support Vector Machines.

## Dataset

The project uses a publicly available heart disease dataset (e.g., [UCI Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/Heart+Disease)). The dataset typically includes features like:

- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol level
- Fasting blood sugar
- Rest ECG results
- Maximum heart rate achieved
- Exercise-induced angina
- ST depression
- Number of major vessels colored by fluoroscopy
- Thalassemia

You can download the dataset from the [UCI repository](https://archive.ics.uci.edu/ml/datasets/Heart+Disease) or include your own.

## Installation

1. Clone the repository:
    ```bash
    git clone https://github.com/RAJOLIYASWANTHREDDY/Heart-Disease-Prediction.git
    cd Heart-Disease-Prediction
    ```

2. Install dependencies (Python 3.x required):
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1. Prepare your dataset in CSV format (see [Dataset](#dataset)).
2. Run the main script to train and evaluate models:
    ```bash
    python main.py
    ```
3. For custom predictions, use:
    ```python
    # Example usage
    from model import predict_heart_disease
    result = predict_heart_disease([age, sex, cp, ...])
    print("Heart Disease Prediction:", result)
    ```

## Model Details

- Data is preprocessed: missing values handled, categorical variables encoded, features scaled.
- Multiple ML models are trained and evaluated.
- Model performance is measured using accuracy, precision, recall, F1-score, and ROC-AUC.

## Results

| Model              | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|--------------------|----------|-----------|--------|----------|---------|
| Logistic Regression| 0.85     | 0.86      | 0.83   | 0.84     | 0.89    |
| Random Forest      | 0.87     | 0.88      | 0.85   | 0.86     | 0.91    |
| SVM                | 0.84     | 0.85      | 0.82   | 0.83     | 0.88    |

*(Replace with your own results if different)*

## Contributing

Contributions are welcome! Please open issues and pull requests for improvements, bug fixes, and new features.

## License

This project is licensed under the [MIT License](LICENSE).

---

**Contact:** For any queries, reach out via [GitHub Issues](https://github.com/RAJOLIYASWANTHREDDY/Heart-Disease-Prediction/issues).
