\# Task 4: NLP Sentiment Analysis



\## Project Overview



This project implements a Natural Language Processing (NLP) pipeline to classify customer product reviews as either positive or negative.



The project was completed as part of the Datheon Machine Learning and Data Science Internship. It follows the supplied task requirements and uses the sentiment review dataset provided by Datheon.



The workflow includes text preprocessing, TF-IDF feature extraction, machine learning model training, model evaluation, and a custom prediction function.



\## Objectives



\- Clean and preprocess customer review text.

\- Convert text into numerical features using TF-IDF.

\- Train a Multinomial Naive Bayes classifier.

\- Train Logistic Regression as a comparison model.

\- Evaluate both models using classification metrics.

\- Implement a `predict\_sentiment()` function for custom reviews.



\## Dataset



\*\*Source:\*\* \[Datheon Sentiment Reviews Dataset](https://www.datheon.in/datasets/sentiment\_reviews.csv)



The supplied dataset contains 10 customer reviews with three columns:



\- `review\_id`: Unique review identifier.

\- `review\_text`: Customer review text.

\- `sentiment`: Review sentiment label.



Original sentiment distribution:



| Sentiment | Records |

|---|---:|

| Positive | 5 |

| Negative | 4 |

| Neutral | 1 |

| \*\*Total\*\* | \*\*10\*\* |



This task focuses on binary sentiment classification. The single neutral record was excluded from the binary modelling dataset, leaving 9 records: 5 positive and 4 negative.



The original dataset remains unchanged.



\## Technologies and Libraries



\- Python 3.12

\- Pandas

\- NumPy

\- NLTK

\- Scikit-learn

\- Jupyter Notebook

\- Matplotlib

\- Seaborn



\## Project Structure



```text

Task\_4\_NLP\_Sentiment/

│

├── data/

│   ├── raw/

│   │   └── sentiment\_reviews.csv

│   └── processed/

│

├── notebooks/

│   └── sentiment\_analysis.ipynb

│

├── reports/

│

├── src/

│

├── requirements.txt

└── README.md

```



The local `.venv` environment is excluded from version control.



\## Methodology



\### 1. Data Inspection



\- Loaded the supplied CSV dataset using Pandas.

\- Examined dataset dimensions, column types, missing values, duplicate reviews, and sentiment distribution.

\- Created a binary modelling dataset containing only positive and negative reviews.



\### 2. Text Preprocessing



NLTK was used to preprocess the review text through:



\- Lowercasing.

\- HTML tag removal.

\- Punctuation and non-alphabetic character removal.

\- Tokenisation.

\- English stopword removal while preserving negation words such as "not", "no", and "never".

\- Part-of-speech-aware lemmatisation using WordNet.



\### 3. Train-Test Split



The binary dataset was divided into training and testing subsets using a stratified split.



\- Training records: 6

\- Testing records: 3

\- Random state: 42



\### 4. TF-IDF Feature Extraction



`TfidfVectorizer` transformed the cleaned review text into numerical feature matrices.



Configuration:



\- Maximum features: 5,000

\- Features learned from training data: 38



The vectoriser was fitted on the training data and then used to transform the testing data to avoid data leakage.



\### 5. Model Training



Two classification algorithms were trained:



\*\*Multinomial Naive Bayes\*\*

\- Used as the primary sentiment classifier.

\- Suitable for classification tasks involving non-negative text features.



\*\*Logistic Regression\*\*

\- Used as a comparison model.

\- Trained using the same TF-IDF feature matrices.



\### 6. Model Evaluation



The models were evaluated using:



\- Accuracy

\- Precision

\- Recall

\- F1-score

\- Confusion matrix



Both models achieved the following results on the three-record test set:



| Metric | Multinomial Naive Bayes | Logistic Regression |

|---|---:|---:|

| Accuracy | 66.67% | 66.67% |

| Macro Precision | 75.00% | 75.00% |

| Macro Recall | 75.00% | 75.00% |

| Macro F1-score | 66.67% | 66.67% |



\## Custom Prediction Function



A custom `predict\_sentiment()` function was implemented to accept new review text, apply the same preprocessing and TF-IDF transformation, and return a predicted sentiment.



Example:



```python

predict\_sentiment("I absolutely love this product!")

```



The function returns either `positive` or `negative`.



\## Limitations



The supplied dataset is very small:



\- Only 10 original reviews are available.

\- Only 9 records are suitable for binary classification.

\- The test set contains just 3 reviews.



Consequently, the reported evaluation metrics are illustrative and should not be interpreted as reliable evidence of generalisation to unseen customer reviews.



A larger and more diverse dataset would be required for a meaningful assessment of real-world performance.



\## Potential Improvements



\- Evaluate the pipeline on a substantially larger labelled dataset.

\- Apply cross-validation when sufficient data is available.

\- Explore additional NLP classification algorithms.

\- Investigate more advanced text representations.

\- Improve the diversity of review examples and sentiment coverage.



\## How to Run the Project



\### 1. Clone the repository



Replace the placeholder with the actual GitHub repository URL after publishing the project.



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

```



\### 2. Navigate to the project directory



```bash

cd Task\_4\_NLP\_Sentiment

```



\### 3. Create a virtual environment



```bash

python -m venv .venv

```



\### 4. Activate the environment on Windows



```cmd

.venv\\Scripts\\activate

```



\### 5. Install dependencies



```bash

python -m pip install -r requirements.txt

```



\### 6. Download required NLTK resources



Run:



```python

import nltk



nltk.download("stopwords")

nltk.download("wordnet")

nltk.download("omw-1.4")

nltk.download("averaged\_perceptron\_tagger\_eng")

```



\### 7. Open the notebook



Open `notebooks/sentiment\_analysis.ipynb` in VS Code or Jupyter Notebook and select the project's Python environment.



\## Project Status



The core NLP pipeline, model comparison, evaluation, and custom prediction function have been implemented.



This project was developed for the Datheon Machine Learning and Data Science Internship, Task 4.