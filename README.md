## Title: Fake News Detection

## Executive Summary
This project uses Machine Learning and NLP techniques to identify whether a news article is real or fake.

## Problem
Fake news spreads misinformation quickly online. The aim is to automatically classify articles as real or fake based on text content and source credibility.

## Methodology
1. Data cleaning (removed duplicates and missing values)
2. Source credibility analysis
3. Keyword detection using NLP and TF-IDF
4. Sentiment and sensationalism analysis
5. Feature engineering (keyword frequency + source credibility)
6. Models: Logistic Regression, Random Forest, SVM
7. Evaluation metrics: Accuracy, Precision, Recall, F1 score

## Flow

**Data Collection**  
⬇️  
**Data Preprocessing**  
⬇️  
**Text Vectorization (TF-IDF)**  
⬇️  
**Define and Calculate Features**  
⬇️  
**Apply Machine Learning Algorithms (Logistic Regression, Random Forest, SVM)**  
⬇️  
**Testing**  
⬇️  
**Evaluation (Accuracy, Precision, Recall, F1-Score)**  
⬇️  
**Results and Conclusions**



## Skills
Python · Pandas · NumPy · Scikit-Learn · Matplotlib · Seaborn · NLP · TF-IDF · Machine Learning

## Results
- Random Forest achieved the best balance of accuracy and F1 score.  
- Title length and source credibility were strong predictors of fakeness.

## Recommendations
- Integrate BERT for better text understanding.  
- Add social-media sharing features for context.  
- Deploy as a web API for real-time detection.
