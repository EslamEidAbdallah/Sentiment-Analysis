# Sentiment Analysis on Reddit & Twitter Data

This project focuses on analyzing text data from **Reddit** and **Twitter** to perform sentiment classification (Negative, Neutral, Positive).  
The main goal was to clean the text, visualize it, and build a machine learning model to predict the sentiment with good accuracy.

---

## Project Overview

### 1. Dataset
- **Reddit_Data.csv**
- **Twitter_Data.csv**

Both datasets contain text posts with labeled sentiments:
- `-1` → Negative  
- `0`  → Neutral  
- `1`  → Positive  

### 2. Data Cleaning
- Removed missing values.  
- Fixed encoding issues in text (like `â€™`, `â€¦`, etc.).  
- Removed URLs, mentions (`@user`), hashtags, and special characters.  
- Converted text to lowercase.  
- Removed stopwords (using NLTK).  
- Applied stemming using **SnowballStemmer**.  

### 3. Exploratory Data Analysis
- Checked dataset info and shape.  
- Visualized word distributions using **WordCloud** for negative, neutral, and positive classes.  

### 4. Feature Engineering
- Applied **TF-IDF Vectorizer** to convert cleaned and stemmed text into numerical features.  

### 5. Model Training
- Applied **Logistic Regression** for sentiment classification.  
- Data was split into training and testing sets.  

### 6. Model Evaluation
The model achieved:  
- **Accuracy:** ~0.85  
- **Classification Report:**  
  - Negative: Precision 0.76, Recall 0.81  
  - Neutral: Precision 0.83, Recall 0.92  
  - Positive: Precision 0.92, Recall 0.81  

- **Confusion Matrix:** Visualized with normalized values using `ConfusionMatrixDisplay`.

---

## Technologies Used
- **Python**  
- **Pandas, NumPy**  
- **NLTK (stopwords, stemming)**  
- **Matplotlib, Seaborn, WordCloud**  
- **Scikit-learn (Logistic Regression, TF-IDF, train_test_split, metrics)**  

---

## Results
The Logistic Regression model performed well with **~85% accuracy**.  
The model is able to distinguish between positive, neutral, and negative sentiments effectively on both Reddit and Twitter datasets.  



---
