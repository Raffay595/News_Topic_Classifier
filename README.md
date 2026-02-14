# News Topic Classifier using BERT

## Project Overview

This project implements a News Topic Classification system using a fine-tuned BERT (Bidirectional Encoder Representations from Transformers) model. The model classifies news headlines into one of four categories:

- World  
- Sports  
- Business  
- Sci/Tech  

The system is trained on the AG News dataset and deployed locally using Gradio for real-time interaction.

---

## Objective

The goal of this project is to:

- Apply transfer learning using a pretrained transformer model
- Fine-tune `bert-base-uncased` for multi-class text classification
- Evaluate performance using Accuracy and F1-score
- Deploy the trained model as an interactive web application

---

## Dataset

- **Dataset:** AG News
- **Source:** Hugging Face Datasets
- **Classes:** 4
- **Training Samples:** 120,000
- **Test Samples:** 7,600

Each sample contains a news headline and a corresponding topic label.

---

## Model Details

- **Base Model:** `bert-base-uncased`
- **Task Type:** Multi-class text classification
- **Max Sequence Length:** 128
- **Epochs:** 3
- **Optimizer:** AdamW
- **Learning Rate:** 2e-5
- **Evaluation Metrics:** Accuracy, Weighted F1-score

The pretrained BERT model was fine-tuned on the AG News dataset using Hugging Face's Trainer API.

---

## Model Performance

After fine-tuning:

- **Accuracy:** ~94%
- **Weighted F1-score:** ~0.94

The high F1-score indicates balanced performance across all four categories.

---

## Training the Model

Run the training script:

**python train.py**

After training completes, the fine-tuned model will be saved inside:

*news_bert_model/*

---

## Running the Application (Local Deployment)

Start the Gradio app:

**python app.py**

Open the local URL shown in the terminal

---

## Skills Demonstrated

- Natural Language Processing using Transformers
- Transfer Learning & Fine-tuning
- Model Evaluation (Accuracy & F1-score)
- Text Tokenization & Preprocessing
- Lightweight Model Deployment with Gradio

---

## Key Learnings

- Transformer-based models capture contextual meaning effectively.
- Fine-tuning pretrained models significantly improves performance.
- Proper evaluation metrics are essential for multi-class classification.
- Deployment bridges the gap between research and real-world use.

---


