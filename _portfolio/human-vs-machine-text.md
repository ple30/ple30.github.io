---
title: "Human vs Machine Text Classifier"
excerpt: "Unimelb COMP90051: Classifying text as human- or machine-generated across two domains, comparing **Naive Bayes** and **Logistic Regression** baselines against a **Multi-task CNN** built in **PyTorch** and tuned with **Optuna**."
collection: portfolio
date: 2025-05-30
---
- Built bag-of-words baselines with scikit-learn (Multinomial Naive Bayes and Logistic Regression), tuning Logistic Regression with 5-fold cross-validated grid search, and evaluated both on a held-out validation set
- Designed a multi-task CNN in PyTorch with a main head classifying human vs machine text and a secondary domain-classification head trained through a gradient reversal layer
- Tuned the CNN's embedding size, number and size of convolution filters, dropout and learning rate with Optuna, using trial pruning to cut search time
- Produced final test-set predictions by averaging the predicted probabilities of the CNN and Logistic Regression models

- [**Code**](https://github.com/ple30/human-vs-machine-text.git)
