# Implementation of all classical ML Algorithms 

This repository contains implementations of **classical machine learning algorithms** on a **single standardized dataset**. The goal is to demonstrate and compare different ML algorithms using the same data preprocessing pipeline and evaluation metrics.

## 📊 Dataset

**Dataset Name:** Cirrhosis Patient Survival Dataset

**Source:** [Kaggle - Cirrhosis Patient Survival Dataset](https://www.kaggle.com/datasets/fedesoriano/cirrhosis-patient-survival-dataset)

**Description:** This dataset contains medical data of cirrhosis patients with clinical and laboratory variables. The target variable is patient status (Status_D for predicting outcomes).

**Size:** Contains approximately 418 samples with 20 clinical and demographic features

**Features Include:**
- Age
- Gender
- Bilirubin levels
- Cholesterol
- Albumin
- Copper
- Alkaline Phosphatase
- And other clinical indicators

## 🎯 Project Objective

Implement and evaluate various classical machine learning algorithms on the Cirrhosis dataset, including:
- Linear Regression
- Logistic Regression
- Decision Trees
- Random Forest
- Support Vector Machines (SVM)
- K-Nearest Neighbors (KNN)
- Naive Bayes
- And more...

## 📁 Project Structure

```
All-ML-Algo-Implementation/
├── exp1.ipynb          # Experiment 1 - Algorithm implementation
├── exp2.ipynb          # Experiment 2 - Algorithm implementation
├── exp3.ipynb          # Experiment 3 - Linear Regression (Main)
├── cirrhosis.csv       # Dataset (in .gitignore)
├── Dataset/            # Dataset folder (in .gitignore)
├── .gitignore          # Git ignore file
└── README.md           # This file
```

## 🔧 Setup & Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/SanjanaTech19/All-ML-Algo-Implementation.git
   cd All-ML-Algo-Implementation
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   Or install manually:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```

3. **Download the dataset:**
   - Download from [Kaggle](https://www.kaggle.com/datasets/fedesoriano/cirrhosis-patient-survival-dataset)
   - Place `cirrhosis.csv` in the project root directory

4. **Run Jupyter notebooks:**
   ```bash
   jupyter notebook
   ```

## 📖 Notebooks Overview

- **exp1.ipynb** - Initial experiments with data analysis
- **exp2.ipynb** - Additional exploratory analysis
- **exp3.ipynb** - **Linear Regression Implementation** (Complete Pipeline)
  - Data preprocessing
  - Missing value handling
  - Feature scaling
  - One-hot encoding
  - Train-test split
  - Model training
  - Model evaluation with metrics (MSE, RMSE, R², MAE)
  - Visualization of predictions

## 🚀 Key Features

✅ Complete data preprocessing pipeline  
✅ Missing value imputation (median for numerical, mode for categorical)  
✅ Feature scaling with StandardScaler  
✅ One-hot encoding for categorical variables  
✅ Train-test split (80-20)  
✅ Model evaluation metrics (MSE, RMSE, MAE, R²)  
✅ Visualization of actual vs predicted values  

## 📊 Model Evaluation Metrics

- **MSE (Mean Squared Error):** Average of squared differences
- **RMSE (Root Mean Squared Error):** Square root of MSE
- **MAE (Mean Absolute Error):** Average absolute difference
- **R² Score:** Coefficient of determination (0-1, higher is better)

## 📝 Requirements

- Python 3.7+
- pandas
- numpy
- scikit-learn
- matplotlib
- jupyter

## 🤝 Contributing

Feel free to contribute by:
- Adding new algorithm implementations
- Improving existing code
- Adding more datasets
- Enhancing documentation

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

**Sanjana Tech**  
GitHub: [@SanjanaTech19](https://github.com/SanjanaTech19)

---

**Note:** The dataset files (*.csv, Dataset/ folder) are excluded from version control via .gitignore. Download the dataset separately from Kaggle before running the notebooks.
