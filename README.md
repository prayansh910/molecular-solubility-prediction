# Molecular Solubility Prediction using Machine Learning

## Overview

This project focuses on predicting the solubility of molecules using Machine Learning regression algorithms.

The model uses molecular descriptors such as molecular weight, LogP, number of rotatable bonds, and aromatic proportion to predict molecular solubility (LogS).

The project implements and compares two regression algorithms: Linear Regression and Random Forest Regression.

## Dataset

The project uses the **Delaney Solubility Dataset**, containing 1,144 molecular records.

Dataset Source: [Data Professor - Delaney Solubility Dataset](https://raw.githubusercontent.com/dataprofessor/data/master/delaney_solubility_with_descriptors.csv)

### Features

| Feature | Description |
|---|---|
| MolLogP | Molecular partition coefficient |
| MolWt | Molecular weight |
| NumRotatableBonds | Number of rotatable bonds |
| AromaticProportion | Proportion of aromatic atoms |
| logS | Experimental molecular solubility (Target Variable) |

The dataset is loaded directly into the notebook using Pandas.

## Project Workflow

The project follows these steps:

1. Loading the dataset using Pandas.
2. Separating independent variables (X) and dependent variable (y).
3. Splitting the dataset into training and testing sets (80:20).
4. Building and training regression models.
5. Generating predictions on training and testing data.
6. Evaluating model performance.
7. Comparing different regression algorithms.
8. Visualizing actual vs predicted values.

## Machine Learning Models

### 1. Linear Regression

A supervised learning algorithm that establishes a linear relationship between molecular descriptors and molecular solubility.

### 2. Random Forest Regression

An ensemble learning algorithm that combines multiple decision trees to generate predictions.

## Model Evaluation

Both models are evaluated using:

- **Mean Squared Error (MSE):** Measures the average squared difference between actual and predicted values.
- **R² Score:** Measures how much variation in the target variable is explained by the model.

### Results

| Evaluation Metric | Linear Regression | Random Forest |
|---|---:|---:|
| Training MSE | 1.0075 | 1.0282 |
| Training R² | 0.7645 | 0.7597 |
| Testing MSE | 1.0207 | 1.4077 |
| Testing R² | 0.7892 | 0.7092 |

### Observation

Linear Regression achieved better performance than Random Forest on the testing dataset in this experiment.

The results also demonstrate the importance of evaluating models on unseen data rather than relying solely on training performance.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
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

### Option 1: Google Colab

1. Clone or download this repository.
2. Open the `.ipynb` notebook.
3. Upload it to Google Colab.
4. Execute the cells sequentially.

### Option 2: Local Environment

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
pip install pandas numpy scikit-learn matplotlib
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `molecular_solubility_prediction.ipynb` and execute the cells.

## Learning Outcomes

Through this project, I explored:

- Practical implementation of supervised machine learning.
- Data preparation and train-test splitting.
- Regression model training and prediction.
- Model evaluation using MSE and R².
- Understanding overfitting and generalization.
- Comparing Linear Regression and Random Forest algorithms.

## Acknowledgement

Dataset and learning reference: [Data Professor](https://github.com/dataprofessor).

---

**Project Type:** Machine Learning | Regression | Supervised Learning

**Status:** Completed
