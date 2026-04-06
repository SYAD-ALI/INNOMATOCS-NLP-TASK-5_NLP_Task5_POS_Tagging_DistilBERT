# 🚀 NLP Task 5: POS Tagging using DistilBERT

## 📌 Overview

This project focuses on fine-tuning a transformer model (**DistilBERT**) to perform **Part-of-Speech (POS) Tagging**.
The model assigns grammatical labels (like noun, verb, adjective) to each word in a sentence using token classification.

---

## 🎯 Objective

The main goal of this task is to understand and implement **token classification using transformer models** and apply it to POS tagging.

---

## 🛠️ Technologies Used

* Python
* HuggingFace Transformers
* Datasets Library
* PyTorch
* Google Colab

---

## 📊 Dataset

* **Universal Dependencies (English - EWT)**
* Used for training and evaluating POS tagging models

---

## ⚙️ Workflow

1. Load dataset
2. Tokenization using DistilBERT tokenizer
3. Label alignment (handling subwords using `-100`)
4. Model setup using `AutoModelForTokenClassification`
5. Training using HuggingFace Trainer
6. Evaluation using seqeval (Precision, Recall, F1-score)
7. Inference on custom sentences

---

## 🧠 Key Concepts

* Token Classification
* POS Tagging
* Transformer Models (BERT/DistilBERT)
* Subword Tokenization
* Label Alignment

---

## ⚠️ Challenges Faced

* Handling subword tokenization (e.g., *playing → play + ##ing*)
* Aligning labels correctly with tokens
* Understanding sequence-based evaluation metrics

---

## 📈 Results

The model was successfully trained and evaluated.
It is able to predict POS tags for input sentences with good accuracy.

---

## 📝 Example

**Input:**
John works at Google in California

**Output:**

| Word       | POS Tag |
| ---------- | ------- |
| John       | PROPN   |
| works      | VERB    |
| at         | ADP     |
| Google     | PROPN   |
| in         | ADP     |
| California | PROPN   |

---

## 🧪 How to Run

1. Open the notebook in Google Colab
2. Enable GPU (Runtime → Change runtime type → GPU)
3. Run all cells
4. View training, evaluation, and predictions

---

## 🙌 Acknowledgment

Thanks to **Innomatics Research Labs** for providing this NLP task and learning opportunity.

---

## 📌 Author

**Name:** Syad Ali
**Internship ID:** IN126055102

---

## 🔖 Hashtags

#NLP #AI #DataScience #MachineLearning #Transformers
