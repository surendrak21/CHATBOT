# 🤖 Semantic Chatbot using Sentence Transformers

A simple AI-based semantic chatbot built using **Sentence Transformers** and **cosine similarity**.  
This chatbot understands user queries based on **meaning (semantic similarity)** instead of exact keyword matching.

---

## 📌 Project Overview

This project implements a **text-based interactive chatbot** that:
- Converts user queries into embeddings
- Compares them with predefined intent patterns
- Returns the most relevant response using cosine similarity

Unlike rule-based chatbots, this chatbot understands **context and intent**.

---

## 🧠 How the Chatbot Works

1. **Intents Definition**
   - Each intent contains:
     - `tag`
     - `patterns` (possible user inputs)
     - `responses` (bot replies)

2. **Sentence Embeddings**
   - All patterns are converted into vector embeddings using a pre-trained model.

3. **User Input Processing**
   - User input is embedded using the same model.

4. **Similarity Matching**
   - Cosine similarity is calculated between user input and all intent embeddings.

5. **Response Selection**
   - The intent with the highest similarity score is selected.
   - If the score is below a threshold, a fallback response is returned.

---

## 🛠 Tech Stack

- Python
- Sentence Transformers
- HuggingFace Transformers
- PyTorch
- Scikit-learn
- NumPy
- Pandas
- TQDM

---



