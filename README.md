# Malignant Prompt Classification using Multi-layer perceptron & DeBERTa

## Overview

This project focuses on detecting and classifying malicious or harmful prompts using Machine Learning and Transformer. The system analyzes text prompts and categorizes them into different classes to improve AI safety and prompt monitoring.

The project includes two different approaches:

* **Neural Network with Embeddings**
* **Transformer-based Classification using Microsoft DeBERTa-v3**

---

## Features

* Text preprocessing and label encoding
* Prompt classification into multiple categories
* Deep Learning implementation using TensorFlow/Keras
* Transformer fine-tuning using Hugging Face Transformers
* Data visualization and analysis
* Model evaluation using accuracy, confusion matrix, and classification reports

---

## Technologies Used

### Programming Language

* Python

### Libraries & Frameworks

* TensorFlow / Keras
* PyTorch
* Hugging Face Transformers
* Scikit-learn
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

# Dataset

The dataset contains:

* Prompt text
* Prompt category labels
* Embedding vectors

Example categories may include:

* Conversation prompts
* Jailbreak prompts
* Act_as attempts

---

# Project Structure

```bash
├── prjct_(1).ipynb               # DeBERTa Transformer Model
├── Untitled23 (7).ipynb         # ANN using embeddings
├── malignant.csv                # Dataset
├── results/                     # Training outputs
└── README.md
```

---

# Model 1: MLP architecure

## Workflow

1. Load dataset
2. Convert embeddings into numerical arrays
3. Encode labels
4. Train-test split
5. Standardize features
6. Build neural network
7. Train using Early Stopping
8. Evaluate performance

## Architecture

* Dense Layer (256 neurons)
* Dropout (0.4)
* Dense Layer (128 neurons)
* Dropout (0.3)
* Output Softmax Layer

## Evaluation Metrics

* Accuracy Score
* Classification Report
* Confusion Matrix

---

# Model 2: Transformer-Based Classification (DeBERTa-v3)

## Workflow

1. Load prompt dataset
2. Encode category labels
3. Tokenize text using DeBERTa tokenizer
4. Create PyTorch Dataset
5. Fine-tune pretrained model
6. Evaluate transformer performance

## Pretrained Model Used

`microsoft/deberta-v3-base`

## Training Parameters

* Learning Rate: 2e-5
* Batch Size: 8
* Epochs: 4
* Weight Decay: 0.01

---

# Installation

## Clone Repository

```bash
git clone https://github.com/your-username/malignant-prompt-classification.git
cd malignant-prompt-classification
```

## Install Dependencies

```bash
pip install transformers datasets torch scikit-learn pandas numpy tensorflow matplotlib seaborn
```

---

# Running the Project

## Run ANN Model

```bash
jupyter notebook "Untitled23 (7).ipynb"
```

## Run DeBERTa Model

```bash
jupyter notebook "prjct_(1).ipynb"
```

---

# Results

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

---

# Future Improvements

* Add more prompt categories
* Deploy using Flask/Streamlit
* Real-time prompt monitoring system
* Improve dataset size and balance
* Integrate explainable AI techniques

---

# Applications

* AI Safety Systems
* Harmful Prompt Detection
* Chatbot Moderation
* Cybersecurity Monitoring
* Content Filtering

---

# Author

Bhavya Chopra

---

# License

This project is open-source and available under the MIT License.
