# 🐦 Twitter Sentiment Analysis using Machine Learning

A Machine Learning project that performs sentiment analysis on Twitter posts by classifying tweets as **Positive** or **Negative**. The project includes data preprocessing, feature engineering using TF-IDF, model training, evaluation, and sentiment prediction.

---

## 📌 Project Overview

This project uses the **Sentiment140** dataset to build a sentiment classification model. The workflow includes:

- Data loading and preprocessing
- Text cleaning using NLP techniques
- Feature extraction with TF-IDF
- Model training
- Model evaluation
- Saving the trained model
- Predicting sentiment for new tweets

---

## 📂 Project Structure

```
Twitter-Sentiment-Analysis/
│
├── Twitter_Sentiment_Analysis.ipynb
├── README.md
├── .gitignore
├── requirements.txt
├── model.pkl                 # Saved trained model (optional)
├── vectorizer.pkl            # Saved TF-IDF vectorizer (optional)
└── dataset/
    └── training.1600000.processed.noemoticon.csv
```

---

## 📊 Dataset

Dataset used:

**Sentiment140**

- 1.6 Million Tweets
- Binary Sentiment Classification
- Labels:
  - 0 → Negative
  - 4 → Positive

Original Dataset:
https://www.kaggle.com/datasets/kazanova/sentiment140

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Regex
- Pickle
- Matplotlib (optional)
- Jupyter Notebook

---

## ⚙️ Machine Learning Pipeline

1. Load Dataset
2. Data Cleaning
3. Remove URLs, Mentions and Special Characters
4. Tokenization
5. Stopword Removal
6. Stemming
7. TF-IDF Vectorization
8. Train/Test Split
9. Model Training
10. Model Evaluation
11. Save Model

---

## 🚀 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Twitter-Sentiment-Analysis.git
cd Twitter-Sentiment-Analysis
```

Create a virtual environment

```bash
python -m venv venv
```

Activate it

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

Start Jupyter Notebook

```bash
jupyter notebook
```

Open

```
Twitter_Sentiment_Analysis.ipynb
```

Run all cells.

---

## 📈 Example Prediction

Input

```
I absolutely love this phone!
```

Output

```
Positive 😊
```

Input

```
Worst experience ever.
```

Output

```
Negative 😞
```

---

## 📌 Future Improvements

- Deep Learning (LSTM)
- GRU Networks
- BERT/RoBERTa
- Streamlit Web App
- Flask/FastAPI Deployment
- Docker Support
- CI/CD Pipeline

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Open a Pull Request

--

---

## 👤 Author

**Parul Bawa**

Master's Student in AI & Machine Learning  
Technical University of Darmstadt

LinkedIn: https://www.linkedin.com/in/your-linkedin/

GitHub: https://github.com/yourusername
