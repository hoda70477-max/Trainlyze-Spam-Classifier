# Trainlyze – Spam Email & SMS Classifier

## Project Overview
This project develops a Machine Learning model to classify SMS messages as Spam or Ham using NLP.

## Dataset
- Dataset: SMS Spam Collection
- Original samples: 5,572
- Samples after removing duplicates: 5,169
- Ham messages: 4,516
- Spam messages: 653

## Project Workflow
1. Data loading and exploration.
2. Missing values and duplicate analysis.
3. Duplicate removal.
4. Label encoding (Ham = 0, Spam = 1).
5. Text cleaning.
6. Train-test split (80/20).
7. TF-IDF feature extraction.
8. Logistic Regression training.
9. Model evaluation.
10. Interactive prediction.

## Model
- TF-IDF Vectorizer
- Logistic Regression
- Class Weight: Balanced
- Maximum Iterations: 1000

## Model Performance

| Metric | Score |
|---|---:|
| Accuracy | 96.62% |
| Precision | 84.78% |
| Recall | 89.31% |
| F1 Score | 86.99% |

## Confusion Matrix

| | Predicted Ham | Predicted Spam |
|---|---:|---:|
| Actual Ham | 882 | 21 |
| Actual Spam | 14 | 117 |

## Project Files
- spam_prediction.ipynb
- spam_dataset.csv
- spam_classifier_model.pkl
- tfidf_vectorizer.pkl
- requirements.txt
- results/

## Installation
pip install -r requirements.txt

## Limitations
This is an educational Machine Learning project. Predictions are not guaranteed.

## Author
Developed as part of the TRAINLYZE Machine Learning Track.
