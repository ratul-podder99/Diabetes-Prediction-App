# Diabetes Prediction App

A Machine Learning web application built using Streamlit that predicts whether a patient is likely to have diabetes based on medical attributes.

## Project Overview

This project uses the Pima Indians Diabetes Dataset and multiple supervised machine learning classification algorithms to predict diabetes risk.

The application allows users to enter medical information through a web interface and receive real-time predictions.

---

## Features

- Data preprocessing and feature scaling
- Multiple ML model training and evaluation
- ROC Curve comparison
- Best model selection using ROC-AUC
- Saved trained model using Joblib
- Interactive Streamlit web application
- Real-time diabetes prediction

---

## Machine Learning Models Used

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors (KNN)

---

## Evaluation Metrics

The models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

---

## Dataset

Pima Indians Diabetes Dataset:

https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Joblib

---

## Project Structure

```bash
Diabetes-Prediction-App/
│
├── app.py
├── train_model.py
├── diabetes.csv
├── diabetes_model.pkl
├── scaler.pkl
├── requirements.txt
├── README.md
└── .gitignore
```

---

## Installation & Setup

### 1. Clone Repository

```bash
git clone YOUR_GITHUB_REPO_LINK
cd Diabetes-Prediction-App
```

### 2. Create Virtual Environment

#### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Run the Streamlit App

```bash
streamlit run app.py
```

---

## Model Training

To retrain the model:

```bash
python train_model.py
```

---

## Streamlit App Preview

The app takes patient medical information as input and predicts:

- Diabetic
- Non-Diabetic

with probability score.

---

## Future Improvements

- Hyperparameter tuning
- Model explainability using SHAP
- Deployment on Streamlit Cloud
- Docker containerization
- User authentication
- Database integration

---

## Author

Ratul Podder

Final Year CSE Student (Data Science Major)

---

## License

This project is for educational and learning purposes.