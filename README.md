# MAGIC Gamma Telescope Classification

A Machine Learning project that classifies high-energy gamma particles and hadron events using the MAGIC Gamma Telescope dataset. This project compares the performance of multiple machine learning algorithms and a Neural Network for binary classification.

## Project Overview

The MAGIC (Major Atmospheric Gamma Imaging Cherenkov) Telescope detects high-energy gamma rays produced by cosmic sources. The objective of this project is to classify telescope observations into:

- **Gamma (g)** – Signal
- **Hadron (h)** – Background Noise

Several machine learning models are trained and evaluated to determine the most effective classifier.

## Dataset

**Dataset:** MAGIC Gamma Telescope Dataset

Source:
https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope

The dataset contains **19,020 instances** with **10 numerical features** describing image parameters extracted from Cherenkov telescope observations.

### Features

- fLength
- fWidth
- fSize
- fConc
- fConc1
- fAsym
- fM3Long
- fM3Trans
- fAlpha
- fDist

Target:

- Gamma (g) → 1
- Hadron (h) → 0

## Project Workflow

1. Load Dataset
2. Data Preprocessing
3. Label Encoding
4. Exploratory Data Analysis (EDA)
5. Data Standardization
6. Random Oversampling for class balancing
7. Train/Validation/Test Split
8. Model Training
9. Model Evaluation
10. Performance Comparison

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- imbalanced-learn

## Machine Learning Models

The notebook implements and compares:

- K-Nearest Neighbors (KNN)
- Gaussian Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM)
- Artificial Neural Network (TensorFlow/Keras)

## Data Preprocessing

- Binary label encoding
- Feature scaling using StandardScaler
- Random Oversampling to balance classes
- Dataset split:
  - 60% Training
  - 20% Validation
  - 20% Testing


## Evaluation Metrics

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report

## Neural Network Architecture

- Input Layer (10 Features)
- Dense Hidden Layer (ReLU)
- Dropout Layer
- Output Layer (Sigmoid)

Loss Function:
- Binary Crossentropy

Optimizer:
- Adam

Evaluation:
- Accuracy
- Validation Loss
  
## Learning Outcomes

- Data preprocessing
- Feature scaling
- Handling class imbalance
- Model comparison
- Neural Network implementation
- Binary classification
- Performance evaluation

## Future Improvements

- Hyperparameter tuning using GridSearchCV
- Cross-validation
- ROC-AUC analysis
- XGBoost and Random Forest implementation
- Model deployment using Flask or Streamlit
