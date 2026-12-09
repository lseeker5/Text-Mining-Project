# Political Leaning Classification of News Articles

This repository contains the code for my TDDE16 Text Mining individual project at Linköping University.

## Project Overview

This project compares traditional machine learning and transformer-based models for classifying the political leaning of news articles into three categories: Left, Centre, and Right.

It investigates two research questions:

1. How do traditional machine learning and transformer-based models compare in political leaning classification?
2. How does article length relate to classification performance?

## Dataset

The project uses the news article dataset associated with Baly et al. (2020), obtained from Hugging Face:

https://huggingface.co/datasets/siddharthmb/article-bias-prediction-media-splits

After removing duplicate articles, the dataset contains **30,240 articles**.

The data was divided into training (80%), validation (10%), and testing (10%) sets using stratified random sampling.

## Models

Four classification models were evaluated:

- Multinomial Naive Bayes
- Logistic Regression
- DistilBERT
- RoBERTa

The traditional models use TF-IDF features, while the transformer models are fine-tuned using pretrained language models.

## Results

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Naive Bayes | 69.18% | 0.6833 |
| Logistic Regression | 83.04% | 0.8305 |
| DistilBERT | 86.97% | 0.8694 |
| RoBERTa | **92.33%** | **0.9228** |

RoBERTa achieved the highest classification performance in this experiment.

The project also examines classification performance across short, medium, and long articles.

## How to Run

1. Download the project notebook from this repository.
2. Open it in Google Colab.
3. Install any dependencies specified in the notebook.
4. Run the notebook cells in order. A GPU runtime is recommended for transformer fine-tuning.

## References

Baly, R., Da San Martino, G., Glass, J., & Nakov, P. (2020). *We Can Detect Your Bias: Predicting the Political Ideology of News Articles.* Proceedings of EMNLP 2020.

