# CE802 Machine Learning Project

## Overview

This project was completed as part of the CE802 Machine Learning module.

The objective was to investigate different machine learning algorithms for both classification and regression tasks, perform data preprocessing, feature engineering, model selection, hyperparameter tuning, and evaluate model performance.

## Author

**Sandeep Kumar Ramamoorthy**

* MSc Artificial Intelligence
* University of Essex

---

## Project Structure

```text
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── validation.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── training.py
│   ├── evaluation.py
│   └── prediction.py
│
├── results/
│   ├── figures
│   └── outputs
│
├── README.md
└── requirements.txt
```

## Dataset Preprocessing

The following preprocessing techniques were applied:

* Missing value treatment
* Median imputation for selected features
* Feature correlation analysis
* Categorical feature encoding
* One-hot encoding
* Numerical feature scaling

## Machine Learning Models

### Classification Models

* Decision Tree Classifier
* Support Vector Machine (SVM)
* Neural Network Classifier
* Naive Bayes Classifier

### Regression Models

* Linear Regression
* AdaBoost Regressor
* Random Forest Regressor
* Neural Network Regressor

## Hyperparameter Tuning

Several parameters were explored:

### Decision Tree

* max_depth
* min_samples_split
* max_features

### SVM

* Kernel selection
* Gamma
* Regularization parameter C

### Neural Networks

* Hidden layer configurations
* Activation functions
* Number of neurons

### Random Forest

* Number of estimators
* Maximum depth
* Feature selection strategy

## Results

### Classification Performance

| Model          | Accuracy |
| -------------- | -------- |
| Decision Tree  | 0.7978   |
| SVM            | 0.8955   |
| Neural Network | 0.8733   |
| Naive Bayes    | 0.6178   |

Best Classification Model:
**Support Vector Machine (SVM)**

### Regression Performance

| Model                   | R² Score |
| ----------------------- | -------- |
| Linear Regression       | 0.7710   |
| AdaBoost Regressor      | 0.7180   |
| Random Forest Regressor | 0.6824   |
| Neural Network          | 0.9716   |

Best Regression Model:
**Neural Network Regressor**

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* TensorFlow / Keras
* Matplotlib
* Jupyter Notebook

## Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/ce802-machine-learning-project.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python training.py
```

## Key Findings

* Using all available features produced better performance than using only highly correlated features.
* SVM achieved the highest classification accuracy.
* Neural Networks produced the best regression results.
* Feature engineering and preprocessing significantly impacted model performance.

## Future Improvements

* Advanced feature selection techniques
* Ensemble learning methods
* Deep learning architectures
* Automated hyperparameter optimization

## License

This project is for educational and research purposes.
