# 🎬 IMDB Reviews Sentiment Analysis

A deep learning project that classifies **movie reviews** as **positive** or **negative** using Natural Language Processing (NLP) techniques and a dataset of **50,000 reviews**.

---

## 📘 Project Overview

The goal of this project is to build a machine learning model that can **analyze text sentiment** from IMDB movie reviews.  
By leveraging NLP techniques such as tokenization, padding, and word embeddings, the model learns to differentiate between **positive** and **negative** opinions expressed in reviews.

---

## 🧾 Dataset Details

- **Dataset Name:** IMDB Reviews  
- **Format:** CSV file  
- **Total Samples:** 50,000  
- **Columns:**
  - `review`: The movie review text  
  - `sentiment`: Target label (`positive` or `negative`)

Example rows:

| Review (shortened) | Sentiment |
|--------------------|------------|
| "An amazing movie with stunning visuals..." | positive |
| "Poor acting and a weak storyline." | negative |

---

## ⚙️ Project Workflow

1. **Data Preprocessing**
   - Text cleaning (removing HTML tags, punctuation, stopwords)
   - Tokenization and padding sequences
   - Label encoding (positive → 1, negative → 0)

2. **Model Building**
   - Embedding Layer for word representation  
   - LSTM / GRU / Bidirectional LSTM for sequence learning  
   - Dense output layer with Sigmoid activation  

3. **Training & Evaluation**
   - Binary Crossentropy loss  
   - Adam optimizer  
   - Accuracy as the main evaluation metric  

4. **Prediction**
   - Input: Raw text review  
   - Output: Sentiment prediction (`Positive` / `Negative`)

---

## 📊 Results

| Metric | Value |
|:--------|:------|
| Training Accuracy | ~95% |
| Validation Accuracy | ~88% |
| Test Accuracy | ~87% |
| Loss | Binary Crossentropy |

## 🚀 How to Run

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Manwikkk/imdb-sentiment-analysis.git
cd imdb-sentiment-analysis
```

