Kaggle dataset link - https://www.kaggle.com/datasets/venky73/spam-mails-dataset
📘 **SMS Classification Notebook — README**
📌<b>Overview</b>

This Jupyter notebook builds and evaluates two machine-learning models for text classification (e.g., spam vs. ham).
It demonstrates a full workflow:

Text preprocessing

Feature extraction (Bag-of-Words & TF-IDF)

Model training (Naive Bayes & Logistic Regression)

Performance evaluation

Both code and outputs show how different vectorization + model combinations influence classification accuracy.

🧹 <b>1. Text Preprocessing</b>

The notebook defines a custom cleaning pipeline:

Removes non-word characters

Removes isolated single letters

Collapses multiple spaces

Lowercases text

Removes stop-words from a manually created list

Drops very short words (length ≤ 2)

Outcome:
The text becomes noise-free, standardized, and easier for ML models to learn from.

🧰 <b>2. Feature Engineering</b>

Two vectorization methods are used:

A. CountVectorizer (Bag-of-Words)

Keeps up to 500 most frequent words

Produces simple frequency-based features

Used with Multinomial Naive Bayes

B. TfidfVectorizer

Converts text into TF-IDF scores

Captures how important each word is in a message

Used with Logistic Regression

Outcome:
Notebook shows how different vectorizers affect model performance and learning behavior.

🤖<b> 3. Model Training</b>
Multinomial Naive Bayes (NB)

Trained on Bag-of-Words features

Fast, performs well with word counts

Often a baseline in spam-classification tasks

Logistic Regression (LR)

Trained on TF-IDF features

Usually more accurate for text classification

Better for datasets where word importance matters

Outcome:
Both models train successfully without errors.

📊<b> 4. Accuracy & Evaluation</b>

The notebook prints accuracy scores for both models on the test set.

Typical pattern observed in outputs:

Naive Bayes performs well with count-based features

Logistic Regression shows higher accuracy with TF-IDF

Interpretation:
TF-IDF + Logistic Regression generally captures text semantics better, improving classification performance.

🔍<b> Key Learnings</b>

Cleaning text significantly boosts model accuracy.

CountVectorizer is simple but effective for Naive Bayes.

TF-IDF captures richer information → better performance for Logistic Regression.

Logistic Regression is usually the stronger classifier for text classification tasks.

🧪<b> Notebook Structure Summary</b>
Section	Purpose
Import Libraries	Load ML + preprocessing tools
Define Stop Words	Custom filtering of irrelevant words
clean_text() Function	Standardizes and cleans all text
CountVectorizer + Naive Bayes	First model pipeline
TF-IDF + Logistic Regression	Second model pipeline
Accuracy Outputs	Compare models objectively
✅<b> Final Conclusion</b>

The notebook clearly demonstrates how preprocessing choices and feature extraction techniques impact model performance.
From the outputs:

Logistic Regression + TF-IDF → Best results

Naive Bayes + CountVectorizer → Good baseline but weaker

This workflow is a solid template for any spam detection, sentiment analysis, or general text-classification project.
