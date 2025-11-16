# NLP Model Comparison for Sentiment Analysis

## Project Summary

This project is a complete, end-to-end NLP workflow that builds, evaluates, and compares two machine learning models for sentiment analysis. The goal is to determine the most effective algorithm for classifying product review sentiment. The project begins with a raw dataset of 1,000 reviews, applies a full text preprocessing pipeline, and concludes with a detailed performance analysis of both models.

## Core Process

1.  **Data Preprocessing:** The text data was cleaned and standardized using the NLTK library. The process included lowercasing, punctuation removal, tokenization, stopword removal, and lemmatization.

2.  **Feature Extraction:** Cleaned text was converted into numerical features using the TF-IDF (Term Frequency-Inverse Document Frequency) vectorization method.

3.  **Model Training (Baseline):** A baseline model was trained using Logistic Regression.

4.  **Model Training (Comparison):** A second model, LinearSVC (Linear Support Vector Classifier), was trained on the same data for a direct performance comparison.

5.  **Evaluation:** Both models were evaluated using a full suite of metrics including accuracy, precision, recall, F1-score, and a confusion matrix.

# Setup and Installation

To run this project, you'll need to set up a Python environment. Using a virtual environment is highly recommended.

Clone the repository (or download the files).

Create and activate a virtual environment:

# Create the environment
python -m venv venv

# Activate on Windows
.\venv\Scripts\activate

# Activate on macOS/Linux
source venv/bin/activate


# README from Task A, Data Collection and Preparation.
What These Tools Do

This project uses a few tools to work with the data. Here is a simple description of what each one does.

pandas: This tool helps us load and work with our data in a table, kind of like a spreadsheet in a program. It makes it easy to organize the sentences and their labels.

nltk: This stands for the Natural Language Toolkit. It is a library made for working with human language. We use it to break sentences into single words and to clean those words up.

notebook: This tool lets us use a Jupyter Notebook. A notebook is a file that lets us write and run code in small parts, and also write notes right next to the code. It is helpful for seeing our work step by step.


Install the required packages:
### This is for Part 1 - Data Prep
pip install -r requirements.txt

### This is for Part 2 - Creating and Training our Model
pip install -r requirements2.txt

Download NLTK Data:
The NLTK library requires specific data packages for its functions. You can download these by running the following Python commands once:

import nltk
nltk.download('punkt')      # For tokenization
nltk.download('stopwords')  # For stopword removal
nltk.download('wordnet')    # For lemmatization


How to Run

All the data loading, preprocessing, and analysis for this project are contained in the Jupyter Notebook.

Make sure your virtual environment is activated.

Launch Jupyter Notebook from your terminal:

jupyter notebook


In the Jupyter interface that opens in your browser, click on and open the sentiment_preprocessing.ipynb file.