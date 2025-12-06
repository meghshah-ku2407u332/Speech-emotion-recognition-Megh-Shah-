
# ⭐ Speech Emotion Recognition Using CNN & Bidirectional LSTM (with MFCC Features)

A Semester-3 AIML project by **Megh Shah** & **Jay Barot**
(AIML-A, Academic Year 2024–2028)

---

## 📌 Project Overview

This project focuses on **Speech Emotion Recognition (SER)** using the **RAVDESS Emotional Speech Audio Dataset**.
We built two models:

1. **Baseline Model — CNN (Convolutional Neural Network)**
2. **Improved Model — Bidirectional LSTM (BiLSTM)**

The original GitHub project used only a CNN.
We **modified and upgraded** the model to use **Bidirectional LSTMs** along with **multiple audio features** like MFCC, Chroma, Zero-Crossing Rate, Delta, etc., to achieve better temporal understanding of emotions.

This repository contains the **modified code**, **comparisons**, and **results**.

---

## 🎯 Objective

To recognise human emotions such as **happy, sad, angry, fear, disgust, neutral, and surprise** using audio signals, and compare performance between **CNN-based** and **LSTM-based** architectures.

---

## 🎧 Dataset Used — RAVDESS

The **RAVDESS Emotional Speech Audio** dataset contains:

* 1,440 audio recordings
* 24 professional actors (12 male, 12 female)
* 8 emotions + neutral
* High-quality 48kHz WAV files
* Each sample approx. 3–4 seconds

It is widely used in SER research because it is **clean**, **balanced**, and **emotionally expressive**.

---

## 🧠 Model 1: CNN-Based Approach (Original)

The first version of the model used:

* **MFCC features** as input
* Convolution + pooling layers
* Fully connected layers for classification

CNNs are excellent at learning **local spectral patterns**.
This model achieved **~92–94% accuracy**, but struggled with **temporal (sequence) information**, which is important in speech.

---

## 🔁 Model 2: Bidirectional LSTM-Based Approach (Modified)

To improve temporal understanding, we replaced the CNN with a **Bidirectional LSTM network**.

Key improvements:

* Uses **MFCC + Chroma + ZCR + Delta features**
* Learns **patterns over time**, not just static frames
* Bidirectional flow gives **context from past + future audio**
* Added **Dropout** & **Batch Normalization** to avoid overfitting

👉 This model achieved **95–97% training accuracy** and **94–96% validation accuracy**.
It performed especially well on emotions that unfold gradually (e.g., sadness, calmness).

---

## 📈 Performance Comparison

| Model                 | Accuracy | Strength                     | Limitation                |
| --------------------- | -------- | ---------------------------- | ------------------------- |
| **CNN**               | ~92–94%  | Good at spatial features     | Weak in temporal patterns |
| **BiLSTM (Modified)** | ~95–97%  | Excellent at sequential data | Slightly slower to train  |

Both training & validation loss graphs showed smoother convergence in the LSTM model.

*(Graphs included inside project notebook.)*

---

## 🛠 Technologies & Libraries Used

* Python
* NumPy, Pandas
* Librosa (audio processing)
* Matplotlib / Seaborn
* TensorFlow / Keras
* Scikit-learn

---

## 📂 Project Structure

```
├── Rai project modified code.ipynb   # Main notebook
├── model_results/                    # Graphs & outputs (optional)
└── README.md                         # Project documentation
```

---

## ▶️ How to Run the Project

1. Install required libraries:

```bash
pip install librosa tensorflow numpy pandas matplotlib
```

2. Download the RAVDESS dataset from Kaggle.

3. Place audio files in a folder called `data/`.

4. Open the notebook:

```bash
jupyter notebook "Rai project modified code.ipynb"
```

5. Run all cells to:

* Extract features
* Train CNN model (optional)
* Train BiLSTM model (final)
* Generate accuracy/loss graphs

---

## 🔮 Future Improvements

* Add **Attention Mechanism** for better feature focus
* Use **transformers** for end-to-end audio modeling
* Create a **real-time speech emotion recognition app**
* Increase dataset size for better generalization

---

## 👥 Author

**Megh Shah (KU2407U332)**
AIML-A, Semester 3
