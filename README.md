#  California Housing Price Prediction using DNN (PyTorch)

This project focuses on predicting **California housing prices** using a **Deep Neural Network (DNN)** built with **PyTorch**.  
It demonstrates a complete **machine learning pipeline** for a regression task on tabular data, from preprocessing to model evaluation.

---

##  Project Workflow

###  Exploratory Data Analysis (EDA)
- Analyzed feature distributions
- Visualized the target variable
- Identified missing values and outliers

###  Data Preprocessing
- Handled missing values using **Median Imputation**
- Processed categorical features using **One-Hot Encoding**
- Applied **Standard Scaling**
- Split the dataset into training and testing sets

###  Model Architecture
A simple Deep Neural Network for regression:

- Input Layer → based on number of features  
- Hidden Layers:
  - Linear (64) + ReLU
  - Linear (32) + ReLU
- Output Layer:
  - Linear (1)

Implemented using **PyTorch**.

---

##  Training Details

- Loss Function: **Mean Squared Error (MSE)**
- Optimizer: **Adam**
- Epochs: 70

---

## Evaluation Metrics

The model was evaluated on the test set using:

- **MAE (Mean Absolute Error)** ≈ 35,000  
- **RMSE (Root Mean Squared Error)** ≈ 52,000  
- **R² Score** ≈ 0.78  

These results indicate that the model captures most of the variance in housing prices and generalizes well to unseen data.

---

##  Project Structure

california-housing-dnn/
│
├── data/
│   └── california_housing.csv
│
├── notebooks/
│   └── california_housing_dnn.ipynb
│
├── models/
│   └── dnn_regressor.pth
│
├── src/
│   ├── preprocessing.py
│   ├── model.py
│   └── train.py
│
└── README.md










