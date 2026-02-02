# Salary Prediction Using Artificial Neural Network

## Overview
This project focuses on predicting an individual's salary based on various personal and financial attributes using an Artificial Neural Network (ANN). The model is trained on a dataset containing customer financial and demographic information and deployed as an interactive web application using Streamlit.

The system helps businesses or analysts estimate potential salaries for individuals given input features.

## Objective
To build a regression-based deep learning application capable of predicting salaries automatically using an ANN, and demonstrate deployment through a web interface for real-time prediction.

## Features
- Predicts individual salaries based on multiple input features
- Regression model using ANN
- Real-time prediction via Streamlit web app
- Pretrained model and preprocessor loading
- Clean and modular project structure
- Easily extensible for additional features or datasets

## Model and Methodology
- **Task:** Regression (predict continuous values)
- **Model:** Artificial Neural Network (ANN)
- **Framework:** TensorFlow / Keras
- **Input Processing:** StandardScaler for numerical features, OneHotEncoder for categorical features
- **Output:** Predicted salary

## Tech Stack
- Python
- TensorFlow / Keras
- Scikit-learn (preprocessing)
- Pandas, NumPy (data handling)
- Streamlit (web app deployment)


## How to Run
1. Install dependencies:
```bash
pip install -r requirements.txt
streamlit run app.py
