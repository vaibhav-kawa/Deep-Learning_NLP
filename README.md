# IMDb Sentiment Analysis (NLP Project)

This project performs sentiment analysis on IMDb movie reviews using Natural Language Processing (NLP) techniques and machine learning models. The goal is to classify reviews as positive or negative based on their content.


## Dataset

The dataset used is the IMDb Movie Reviews dataset, which contains:
- 50,000 reviews
- Columns:
  - review → text of the review
  - sentiment → positive / negative label


## Project Workflow

### 1. Data Loading and Exploration
- Loaded dataset using pandas
- Checked dataset structure and basic information
- Visualized sentiment distribution

### 2. Data Cleaning
- Removed missing values
- Reset index

### 3. Text Preprocessing
- Converted text to lowercase
- Removed punctuation and numbers
- Removed stopwords (keeping important words like "not")
- Applied lemmatization

A new column `clean_text` is created after preprocessing.

### 4. Label Encoding
- Converted sentiment labels into numeric form (0 and 1)

### 5. Train-Test Split
- Split dataset into training and testing sets (80/20)

### 6. Feature Extraction
- Used TF-IDF vectorization
- Parameters:
  - max_features = 20000
  - ngram_range = (1,2)

### 7. Model Training
The following models were trained:
- Multinomial Naive Bayes
- Logistic Regression

### 8. Evaluation
- Compared models using accuracy
- Generated classification reports


## Results

Both models performed well, with Logistic Regression slightly outperforming Naive Bayes.


## Technologies Used

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- NLTK  
- Scikit-learn  


## How to Run

1. Download the dataset (IMDB Dataset.csv)
2. Open the Jupyter Notebook file
3. Run all cells step by step

For Google Colab:
- Upload the dataset when prompted


## Notes

- Stopwords were customized to keep important negation words like "not"
- TF-IDF with bigrams improved performance
- Simple models were used for clarity and understanding


## Author

Vaibhav Kawa  
Batch: 1  
PRN: 202301040040
