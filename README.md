# Spam Email Detection Using Logistic Regression

## Project Overview
This project implements a machine learning–based spam detection system that classifies email/SMS messages as **Spam** or **Ham (Not Spam)** using **Logistic Regression**.
The system uses **TF-IDF vectorization** for text feature extraction and provides a **Streamlit-based user interface** for real-time prediction.

---

## Objective
To build an automated and efficient spam detection model that accurately classifies messages using text preprocessing and machine learning techniques.

---

## Dataset
**SMS Spam Collection Dataset**

- Source: Kaggle
- Labels:
  - `spam` – Unwanted or promotional messages
  - `ham` – Legitimate messages

---

## Technologies Used
- Python
- Google Colab
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- Streamlit

---

## Project Structure

Spam-Detection/
│
├── app.py # Streamlit application
├── model.pkl # Trained Logistic Regression model
├── vectorizer.pkl # TF-IDF vectorizer
├── spam_detection.ipynb # Model training notebook
├── README.md # Project documentation
└── report.pdf # Final project report


---

## Methodology
1. Data Cleaning and Preprocessing
2. Text Vectorization using TF-IDF
3. Train-Test Split (70%-30%)
4. Logistic Regression Model Training
5. Model Evaluation
6. Web Interface Development using Streamlit

---

## Model Evaluation
The model was evaluated using:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

The model achieved strong performance in identifying spam messages.

---

## How to Run the Project

### Step 1: Install dependencies
```bash
pip install pandas numpy scikit-learn streamlit joblib

streamlit run app.py

Author

Prathama Ghosh
Engineering Student

