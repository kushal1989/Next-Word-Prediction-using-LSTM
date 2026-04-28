# 😊 Next Word Prediction System (LSTM-based NLP)

---

## 📌 Project Overview

This project is an **End-to-End Natural Language Processing (NLP) system** that predicts the next word in a sentence using a **Bidirectional LSTM (Long Short-Term Memory)** model.

The system is trained on a **Teluglish dataset** (Telugu + English mixed language in Roman script), making it suitable for real-world applications like **text autocomplete, chat assistants, and typing suggestion systems**.

---

## 🎯 Objectives

- Build a complete NLP pipeline for next word prediction  
- Train a deep learning model from scratch (no pretrained embeddings)  
- Handle code-mixed language (Teluglish)  
- Generate context-aware word predictions  
- Provide multiple suggestions (Top-K predictions)  

---

## 🧠 Key Features

- Next word prediction using LSTM  
- Supports Top-K suggestions (multiple outputs)  
- Sentence completion capability  
- Handles mixed-language input (Teluglish)  
- Efficient training using sparse labels  
- Clean and structured dataset  

---

## ⚙️ Tech Stack

- Python  
- TensorFlow / Keras  
- NumPy  
- NLP preprocessing techniques  

---

## 🔄 Workflow

### 1. Data Preprocessing

- Loaded custom Teluglish dataset  
- Cleaned and normalized text  
- Converted sentences into sequences  

---

### 2. Tokenization

- Used Keras Tokenizer  
- Converted words into numerical indices  
- Built vocabulary for model training  

---

### 3. Sequence Generation

- Created input-output pairs  

---

### 4. Padding

- Applied padding to ensure fixed-length input  
- Maintained uniform sequence size for LSTM  

---

### 5. Model Architecture


- Embedding Layer: Learns word representations  
- Bidirectional LSTM: Captures context from both directions  
- LSTM Layer: Learns sequence dependencies  
- Dense + Softmax: Predicts next word  

---

## 🧠 Model Details

- Input Length: ~12–20 words  
- Vocabulary Size: Based on dataset  
- Optimizer: Adam  
- Loss Function: Sparse Categorical Crossentropy  
- Evaluation Metric: Accuracy  

---

## 📊 Results

- Training Accuracy: ~55%  
- Validation Accuracy: ~55%  

The model performs well for structured conversational patterns and generates meaningful predictions.

---


---

## 🎯 Features Implemented

### ✔ Next Word Prediction

- Predicts the next word based on input sequence  

### ✔ Top-K Suggestions

- Provides multiple possible next words  

### ✔ Sentence Completion

- Generates full sentences from partial input  

---

## ⚠️ Limitations

- Performance depends on dataset quality  
- Limited vocabulary restricts prediction diversity  
- Mixed language complexity affects accuracy  
- Cannot handle completely unseen contexts  

---

## 🚀 Future Improvements

- Integrate pretrained embeddings (GloVe / FastText)  
- Build real-time UI using Streamlit  
- Improve dataset with real conversational data  
- Add multilingual support  
- Implement transformer-based models  

---

## 🏁 Conclusion

This project demonstrates a complete **NLP + Deep Learning pipeline** using LSTM for sequence prediction. It highlights how language models can be trained from scratch to generate meaningful next-word suggestions in code-mixed languages.

---



