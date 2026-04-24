# Sentiment-Analysis-on-IMDb-Reviews-using-NLP-Deep-Learning

## 🚀 Overview
This project implements an **end-to-end sentiment analysis pipeline** on IMDb movie reviews using both **classical machine learning** and **deep learning techniques**.
It focuses on transforming raw textual data into meaningful insights by leveraging **Natural Language Processing (NLP)** and evaluating multiple models to identify the most effective approach for sentiment classification.

## 🎯 Problem Statement
Given a dataset of movie reviews, the objective is to:

* Classify each review as **positive or negative**
* Compare performance of multiple NLP models
* Build a scalable and reproducible text classification pipeline

## 🧠 Solution Approach

The project follows a structured ML pipeline:

1. **Data Cleaning & Preprocessing**
2. **Exploratory Data Analysis (EDA)**
3. **Feature Engineering (BoW, TF-IDF)**
4. **Model Training (ML + DL)**
5. **Evaluation & Comparison**
6. **Insights & Interpretation**

## 📂 Dataset

* **Source:** IMDb Movie Reviews Dataset
* **Size:** 50,000 labeled reviews
* **Classes:** Binary (Positive / Negative)

## ⚙️ Tech Stack

| Category           | Tools               |
| ------------------ | ------------------- |
| Programming        | Python              |
| NLP                | NLTK                |
| ML Models          | Scikit-learn        |
| Deep Learning      | TensorFlow / Keras  |
| Visualization      | Matplotlib, Seaborn |
| Text Visualization | WordCloud           |

## 🔄 Pipeline Architecture

### 🔹 1. Data Preprocessing

* HTML tag removal
* Lowercasing
* Punctuation & number removal
* Tokenization
* Stopword removal
* Lemmatization

### 🔹 2. Exploratory Data Analysis

* Class distribution visualization
* Word frequency analysis
* Word cloud generation

### 🔹 3. Feature Engineering

* **Bag of Words (CountVectorizer)**
* **TF-IDF Vectorization**

### 🔹 4. Model Development

#### Machine Learning Models
* Logistic Regression
* Multinomial Naive Bayes

#### Deep Learning Model

* LSTM (Long Short-Term Memory Network)

### 🔹 5. Model Evaluation

* Accuracy Score
* Precision, Recall, F1-score
* Confusion Matrix

## 📈 Results & Performance

| Model               | Description                      | Performance    |
| ------------------- | -------------------------------- | -------------- |
| Logistic Regression | Strong baseline with TF-IDF      | High (~85–90%) |
| Naive Bayes         | Fast and efficient baseline      | Moderate       |
| LSTM                | Captures sequential dependencies | Best overall   |


## 📊 Key Insights

* TF-IDF outperforms Bag of Words in capturing meaningful features
* Logistic Regression provides a strong and efficient baseline
* LSTM improves performance by capturing contextual relationships
* Proper preprocessing significantly boosts model accuracy

---

## 🏗️ Project Structure

```bash id="proj112"
├── data/
│   └── IMDB Dataset.csv
├── notebooks/
│   └── sentiment_analysis.ipynb
├── src/
│   ├── preprocessing.py
│   ├── models.py
│   └── evaluation.py
├── outputs/
│   ├── plots/
│   └── metrics/
├── requirements.txt
└── README.md
```

---

## ▶️ Getting Started

### 🔹 1. Clone Repository

```bash id="cmd1"
git clone https://github.com/your-username/sentiment-analysis-imdb.git
cd sentiment-analysis-imdb
```

### 🔹 2. Install Dependencies

```bash id="cmd2"
pip install -r requirements.txt
```

## 🔬 Reproducibility

* Fixed random state for consistent results
* Modular pipeline for easy experimentation
* Supports extension to other datasets


## 🚀 Future Enhancements

* Implement Transformer-based models (BERT, RoBERTa)
* Hyperparameter tuning (GridSearch / Optuna)
* Model deployment using Streamlit / FastAPI
* Real-time sentiment analysis API


## 📌 Use Cases

* Product review analysis
* Social media sentiment tracking
* Customer feedback classification
* Brand monitoring


## 🤝 Contribution

Contributions are welcome. Please open an issue or submit a pull request.

## 📜 License

This project is licensed under the MIT License.

## 👨‍💻 Author

**Pran Wasnik**
