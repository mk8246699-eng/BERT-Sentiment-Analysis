# BERT-Based Sentiment Analysis using NLP

## Project Overview
This project implements a pre-trained DistilBERT model for sentiment analysis using Natural Language Processing (NLP).

The model classifies English text into two sentiment categories:
- Positive
- Negative

## Technologies Used
- Python
- Jupyter Notebook
- Hugging Face Transformers
- PyTorch
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Model
The project uses the pre-trained model:
`distilbert/distilbert-base-uncased-finetuned-sst-2-english`

## Project Features
- Sentiment prediction for individual text inputs.
- Batch sentiment analysis.
- Confidence score analysis.
- Text tokenization.
- Sentiment distribution visualization.
- Model evaluation using accuracy, precision, recall, and F1-score.
- Confusion matrix visualization.

## Evaluation
The model achieved 100% on a small manually labeled test sample of 10 examples.

These results are limited to the sample and do not establish general model accuracy.

## Project Structure

```text
BERT-Sentiment-Analysis/
│
├── notebooks/
│   └── bert_sentiment_analysis.ipynb
│
└── README.md