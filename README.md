# Molecular Solubility Prediction using Machine Learning



## Overview

This project explores the application of Machine Learning regression algorithms to predict the solubility of molecules.

Using molecular descriptors as input features, the models learn the relationship between molecular properties and their experimentally measured solubility (LogS).

Two regression algorithms are implemented and compared:

- Linear Regression
- Random Forest Regression

The objective is to understand the complete ML workflow, from loading and preparing the dataset to training, prediction, evaluation, and model comparison.

## Dataset

**Dataset:** Delaney Solubility Dataset

**Source:** [delaney_solubility_with_descriptors - Data Professor - GitHub](https://github.com/dataprofessor/data/blob/master/delaney_solubility_with_descriptors.csv)

The dataset contains 1,144 molecular records and five columns.

### Features Used

| Feature            | Description                               |
| ------------------ | ----------------------------------------- |
| MolLogP            | Molecular partition coefficient           |
| MolWt              | Molecular weight                          |
| NumRotatableBonds  | Number of rotatable bonds                 |
| AromaticProportion | Proportion of aromatic atoms              |
| logS               | Experimental solubility (Target Variable) |

The dataset is loaded directly from its GitHub source using Pandas.

## Project Workflow

The project follows a structured Machine Learning workflow:

1. **Data Loading:** Importing the Delaney dataset using Pandas.
2. **Data Preparation:** Separating input features (X) and target variable (Y).
3. **Train-Test Split:** Dividing the dataset into 80% training data and 20% testing data.
4. **Model Building:** Implementing Linear Regression and Random Forest Regression.
5. **Model Training:** Fitting both algorithms on the training dataset.
6. **Prediction:** Generating predictions for training and testing data.
7. **Model Evaluation:** Evaluating performance using Mean Squared Error and R² Score.
8. **Model Comparison:** Comparing the performance of both regression algorithms.
9. **Data Visualization:** Visualizing experimental and predicted solubility values.

## Machine Learning Models

### 1. Linear Regression

Linear Regression is used to establish a linear relationship between molecular descriptors and the target solubility value.

### 2. Random Forest Regression

Random Forest is an ensemble learning algorithm that combines multiple decision trees to generate predictions.

The implementation uses:

- `max_depth = 2`
- `random_state = 42`

## Model Evaluation

Both models are evaluated using two performance metrics:

- **Mean Squared Error (MSE):** Measures the average squared difference between actual and predicted solubility values. Lower values indicate better predictions.
- **R² Score:** Measures how much variation in the target variable is explained by the model. Higher values generally indicate better explanatory performance.

### Model Performance Comparison

| Metric       | Linear Regression | Random Forest |
| ------------ | ----------------: | ------------: |
| Training MSE |          1.013989 |      1.050251 |
| Testing MSE  |          0.999084 |      1.046995 |
| Training R²  |          0.769513 |      0.761270 |
| Testing R²   |          0.770565 |      0.759562 |

### Observations

- Linear Regression achieved a slightly lower testing MSE than Random Forest.
- Linear Regression also achieved a slightly higher testing R² score.
- Both models show relatively close training and testing performance.
- In this experiment, Linear Regression performed slightly better than Random Forest on unseen testing data.

These results demonstrate that a more complex algorithm does not necessarily guarantee better predictive performance.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## Repository Structure

```text
molecular-solubility-prediction/
│
├── README.md
├── molecular_solubility_prediction.ipynb
└── .gitignore
```

## How to Run

### Google Colab

1. Open the notebook using the Open in Colab button above.
2. Execute the cells sequentially.
3. The dataset will be loaded directly from its GitHub source.
4. Run the training, evaluation, and visualization sections to reproduce the experiment.

### Local Environment

Clone the repository:

```bash
git clone https://github.com/prayansh910/molecular-solubility-prediction.git
```

Navigate to the project directory:

```bash
cd molecular-solubility-prediction
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `molecular_solubility_prediction.ipynb` and execute the notebook cells.

## Learning Outcomes

Through this project, I explored:

- Understanding molecular descriptors and regression-based prediction.
- Preparing datasets for supervised learning.
- Implementing Linear Regression and Random Forest Regression.
- Training models and generating predictions.
- Evaluating model performance using MSE and R².
- Understanding training versus testing performance.
- Comparing different regression algorithms.
- Visualizing actual and predicted values.

## Acknowledgement

Dataset and learning reference: [Data Professor](https://github.com/dataprofessor).

---

**Project Category:** Machine Learning | Supervised Learning | Regression

**Environment:** Google Colab

**Status:** Completed
