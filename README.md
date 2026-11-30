
# Amazon Food Review Sentiment Analysis

CSE 3521 Group Project — The Ohio State University

## Project Overview

This project uses machine learning to classify Amazon food reviews into three sentiment categories:

- Positive (4–5 stars)
- Neutral (3 stars)
- Negative (1–2 stars)

We use Bag-of-Words (BoW) and TF-IDF feature representations to train and compare classical machine learning models and a feedforward neural network.

## Streamlit Application

The application provides three tabs:

- **Analyze a Review:** Enter a food review and compare live sentiment predictions and class probabilities from four trained models.
- **Model Performance:** View final evaluation metrics, training times, and performance comparison charts.
- **About the Project:** Learn about the dataset, preprocessing pipeline, and machine learning methodology.

## Integrated Models

- Multinomial Naive Bayes (BoW)
- Logistic Regression (BoW, tuned C=3)
- Logistic Regression (TF-IDF)
- Feedforward Neural Network (TF-IDF, 128 hidden neurons)

## Final Model Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Naive Bayes (BoW) | 0.826 | 0.596 |
| Logistic Regression (BoW, tuned) | 0.839 | 0.624 |
| Logistic Regression (TF-IDF) | 0.856 | 0.595 |
| Neural Network (TF-IDF) | 0.857 | 0.547 |

Logistic Regression with Bag-of-Words achieved the highest macro F1-score, while the neural network achieved the highest accuracy.

## Running the Application Locally

### 1. Clone the repository

```bash
git clone https://github.com/akhaliq0/cse3521-sentiment-analysis.git
cd cse3521-sentiment-analysis
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Start the application

```bash
python -m streamlit run app.py
```

Open the local URL displayed in the terminal.

## Project Structure

- `app.py` — Streamlit application
- `models/` — Four trained machine learning models
- `data/` — Processed features, fitted vectorizers, and labels
- `notebook/` — Data preprocessing, model training, and evaluation
- `results/` — Final model evaluation results and error analysis
- `report/` — Project reports and figures
- `requirements.txt` — Python dependencies

## Dataset

Amazon Fine Food Reviews:
https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews

The project uses a sample of 50,000 reviews with random seed 43 and a stratified 80/20 training and testing split.

## Limitations

The dataset is imbalanced, with approximately 78% positive reviews. All four models struggle with neutral sentiment, negation, and mixed opinions.


## Deployment

The application is deployed on Streamlit Community Cloud.

**Live Application:** [INSERT YOUR STREAMLIT URL]

**Official Project Repository:**
https://github.com/osu-cse3521-autumn2026/cse3521-sentiment-analysis

The application is hosted from a personal fork due to
the course organization's OAuth access restrictions.

