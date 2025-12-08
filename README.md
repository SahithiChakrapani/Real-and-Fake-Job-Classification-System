# NLP-Based Classification of Fraudulent Job Postings
A Machine Learning project to detect fraudulent job postings using text analytics, feature engineering, and classification algorithms.
## 1. Problem Statement
Online job portals host thousands of job postings every day. Unfortunately, a portion of these postings are fraudulent designed to scam job seekers, collect personal information, or extract money.
Identifying fake jobs manually is inefficient and error prone.
The objective of this project is to build a machine learning system that automatically classifies job postings as real or fake based on their metadata and textual content.

### Dataset
Download the full dataset from:
[https://www.kaggle.com/datasets/real-or-fake-fake-jobposting-prediction](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction)

## 2. What This Project Does

- Cleans and preprocesses job-posting data

- Uses NLP on text fields (job description, requirements)

- Creates TF-IDF features and encoded categorical features

- Trains ML models like Logistic Regression, Random Forest, XGBoost, and AdaBoost

- Evaluates models using accuracy, precision, recall, and ROC-AUC

## 3. Key Skills Demonstrated

- Python (Pandas, NumPy, Scikit-Learn)

- NLP preprocessing (stopwords, lemmatization, TF-IDF)

- Feature engineering & model training

- Binary classification and evaluation

## 4. Future Improvements

- Use transformer-based embeddings (BERT)

- Deploy the model with Flask/FastAPI
