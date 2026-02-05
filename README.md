# Email Spam Detection 📧

## 📌 Project Overview
This project builds a Natural Language Processing (NLP) model to classify emails as 'Spam' or 'Ham' (Non-Spam). It uses **TF-IDF Vectorization** and a **Naive Bayes Classifier** to accurately detect unsolicited emails.

## 📊 Dataset
- **Source:** SMS Spam Collection Dataset
- **Content:** Raw text messages labeled as `spam` or `ham`.

## 🛠 Tech Stack
- **Language:** Python
- **Libraries:** `pandas`, `scikit-learn` (MultinomialNB, TfidfVectorizer), `wordcloud`, `matplotlib`

## ⚙️ Methodology
1. **Text Preprocessing:** Loaded the dataset and handled text encoding.
2. **Visualization:** Generated a **Word Cloud** to visualize the most frequent words found in Spam messages (e.g., "FREE", "WIN", "URGENT").
3. **Vectorization:** Implemented **TF-IDF (Term Frequency-Inverse Document Frequency)** to convert text data into numerical vectors, weighing rare words more heavily.
4. **Model Training:** Trained a **Multinomial Naive Bayes** classifier, which is highly effective for text classification tasks.
5. **Evaluation:** assessed performance using Precision, Recall, and F1-Score.

## 📈 Key Results
- **Accuracy:** High accuracy achieved on the test set.
- **Visuals:** Word Cloud of spam terms and a Confusion Matrix showing correct vs. incorrect classifications.

## 📂 File Structure
- `task4_spam_detection.py`: NLP classification script.
- `spam.csv`: Dataset.
- `task4_wordcloud.png`: Visualization of common spam words.
- `task4_confusion_matrix.png`: Heatmap of model predictions.

---
*Submitted by Udayan Dattatray Dusane for the Oasis Infobyte Data Science Internship (OIBSIP).*