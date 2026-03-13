# Amazon Books Recommendation using LLMs, Conformal Evaluation and Hallucination Detection

## Project Overview

This project explores the use of Large Language Models (LLMs) for rating prediction and recommendation analysis using the Amazon Books dataset.
The objective is to investigate how LLMs can be fine-tuned to predict user ratings based on textual reviews and contextual information, while ensuring prediction reliability through statistical and semantic evaluation techniques.

The pipeline includes data preprocessing, model fine-tuning, classical and statistical evaluation, and hallucination detection using both rule-based and LLM-based approaches.

---

# Dataset

The experiments are conducted on the **Amazon-Books 5** dataset.

This dataset describes user interactions with book-related products on Amazon and includes:

* Book metadata (title, authors, descriptions, product attributes)
* User reviews
* User ratings
* Product information

The dataset provides large-scale coverage of book-related interactions and is suitable for studying content-aware recommendation systems and user preference modeling.

Dataset source:
https://www.kaggle.com/datasets/mohamedbakhet/amazon-books-reviews

---

# Project Pipeline

The proposed pipeline consists of the following stages:

1. Dataset preprocessing and cleaning
2. Prompt construction using the Alpaca format
3. Fine-tuning a Large Language Model
4. Classical evaluation of prediction performance
5. Statistical reliability assessment using conformal prediction
6. Hallucination detection
7. Semantic verification using an LLM as a Judge

Experiments are conducted in two settings:

* **With user history**
* **Without user history**

This comparison allows analyzing the impact of historical user behavior on rating prediction performance.

---

# Data Preprocessing

The preprocessing stage prepares the dataset for model training and evaluation.

The main steps include:

* Merging book metadata and review data
* Removing missing or corrupted entries
* Filtering irrelevant fields
* Cleaning textual data
* Preparing user interaction history
* Generating structured input prompts

The final dataset is formatted for instruction tuning.

Notebook:

Amazon_Books_Preprocessing.ipynb

---

# Prompt Construction

The dataset is converted into an **instruction-following format using Alpaca prompts**.

Each training instance includes:

Input:

* Review summary
* Review text
* Book information
* User interaction history (optional)

Output:

* Predicted rating

Two configurations are prepared:

1. With history
2. Without history

---

# Model Fine-Tuning

The base model used in this project is **Mistral-7B**.

The model is fine-tuned on the processed dataset to predict user ratings.

Training configuration:

* Model: Mistral-7B
* Instruction format: Alpaca prompt
* Epochs: 2
* Hyperparameters: optimized for instruction tuning
* Training method: parameter-efficient fine-tuning

The goal is to adapt the LLM to understand the relationship between review content and rating behavior.

Notebooks:

Amazon_Books_WithHistory.ipynb
Amazon_Books_WithoutHistory.ipynb

---

# Model Evaluation

The model predictions are evaluated using classical regression metrics.

Evaluation metrics:

* RMSE (Root Mean Squared Error)
* MAE (Mean Absolute Error)
* AUC (Area Under the Curve)

These metrics assess the accuracy of rating prediction.

---

# Conformal Prediction

To evaluate the **statistical reliability of predictions**, conformal prediction is applied.

This method provides calibrated prediction intervals with statistical guarantees.

The conformal framework allows:

* Quantifying uncertainty
* Controlling prediction error rates
* Providing reliable rating estimates

Experiments are conducted for both:

* With history
* Without history

---

# Hallucination Detection

Because LLMs may produce inconsistent or unreliable predictions, hallucination detection mechanisms are implemented.

Two types of hallucinations are analyzed:

### Syntactic hallucinations

Detection of structural or formatting inconsistencies in model outputs.

### Uncertainty-based hallucinations

Detection of predictions with high uncertainty or unreliable outputs.

Visualization and statistics are generated to analyze hallucination patterns.

---

# Semantic Verification using LLM as a Judge

To evaluate the **semantic coherence of predicted ratings**, a second LLM is used as an evaluator.

Judge model:

Qwen/Qwen2.5-7B-Instruct

The judge evaluates whether the predicted rating is consistent with:

* Review summary
* User history
* Review content

Each evaluation produces:

* Coherence score
* Verdict
* Explanation

This process allows detecting semantic inconsistencies between predicted ratings and textual evidence.

Notebooks:

LLM as a Judge Amazon_WithHistory.ipynb
LLM as a Judge Amazon_WithoutHistory.ipynb

---

# Visualization and Analysis

Several visualizations are generated to analyze the experimental results, including:

* Prediction error distributions
* Hallucination statistics
* Semantic coherence scores
* Model performance comparisons

These visualizations help interpret the behavior of the model and identify potential weaknesses.

---

# Repository Structure

Amazon_Books_Preprocessing.ipynb
Data preprocessing and dataset preparation

Amazon_Books_WithHistory.ipynb
Fine-tuning and evaluation using user history

Amazon_Books_WithoutHistory.ipynb
Fine-tuning and evaluation without user history

LLM as a Judge Amazon_WithHistory.ipynb
Semantic evaluation using an LLM judge with user history

LLM as a Judge Amazon_WithoutHistory.ipynb
Semantic evaluation using an LLM judge without user history

---

# Research Objective

The main goal of this project is to explore how Large Language Models can be used for rating prediction in recommendation systems while ensuring reliability through statistical calibration and semantic verification.

The study investigates:

* The effectiveness of LLM-based recommendation approaches
* The impact of user history on prediction quality
* The reliability of predictions through conformal prediction
* The detection of hallucinations in LLM outputs
* The use of LLMs as judges for semantic validation

---

# Author

Master Research Project
Computer Science
