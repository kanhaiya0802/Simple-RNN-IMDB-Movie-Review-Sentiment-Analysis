# Simple RNN IMDB Sentiment Analysis

This is a beginner-friendly **Sentiment Analysis project** using a **Simple Recurrent Neural Network (RNN)**. The model predicts whether a movie review is **Positive** or **Negative** based on the IMDB dataset. A simple **Streamlit web app** is included to test the model interactively.

---

## Project Overview

* Dataset: IMDB Movie Reviews
* Model: Simple RNN
* Task: Sentiment Classification (Positive / Negative)
* Interface: Streamlit Web App

---

## Project Structure

```
Simple-RNN-Sentiment-Analysis/
│
├── embedding.ipynb        # Text preprocessing and embedding
├── simplernn.ipynb        # Model creation and training
├── prediction.ipynb      # Model testing
├── main.py               # Streamlit app
├── simple_rnn_imdb.keras # Trained model
└── README.md
```

---

## Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Streamlit

---

## Model Summary

* Embedding layer to convert words into vectors
* Simple RNN layer to process sequences
* Dense layer with sigmoid activation for prediction

Prediction rule:

* Score > 0.5 → Positive
* Score ≤ 0.5 → Negative

---

## Text Preprocessing

1. Convert text to lowercase
2. Convert words to numbers using IMDB word index
3. Pad sequences to fixed length

---

## How to Run

### 1️ Install Dependencies

```bash
pip install numpy tensorflow streamlit
```

### 2️ Run the App

```bash
streamlit run main.py
```

---

## Streamlit App

* Enter a movie review
* Click **Classify**
* View sentiment and prediction score

---

## Future Improvements

* Use LSTM or GRU
* Improve accuracy
* Deploy online

---

## Author

**Kanhaiya Jee**
B.Tech IT Student

---
