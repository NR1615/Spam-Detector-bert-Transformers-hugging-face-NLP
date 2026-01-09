# Spam-Detector-bert-Transformers-hugging-face-NLP

BERT-Powered Spam SMS Detector
This project implements a binary classification model to detect spam messages using BERT (Bidirectional Encoder Representations from Transformers). The model is built using the transformers library by Hugging Face and trained with PyTorch.

Project Overview
The goal of this project is to leverage the power of pre-trained transformer models to accurately classify SMS messages as either "spam" or "ham" (legitimate). The model fine-tunes the bert-base-cased architecture on a labeled SMS dataset.

Dataset
The project uses the SPAM SMS Collection dataset, which contains:

Total Samples: 5,572 messages.

Features: msg (text content) and spam (label: 1 for spam, 0 for ham).

Split: 80% Training, 10% Validation, and 10% Testing.

Model Architecture
The classifier is built on top of the BERT Base Cased model:

Model Core: bert-base-cased.

Dropout: A dropout layer (p=0.3) is added for regularization.

Output Layer: A linear layer mapping the BERT hidden states to 2 output classes.

Optimizer: AdamW with a learning rate of 2e-5.

⚙️ Requirements
To run this notebook, you will need the following libraries:

torch

transformers

pandas

numpy

scikit-learn

matplotlib

seaborn

You can install the primary dependency via:

Bash

pip install transformers
Training Configuration
Max Sequence Length: 512 tokens.

Batch Size: 16.

Epochs: 10.

Scheduler: Linear schedule with warmup.

Performance
The model achieves high accuracy on both validation and test sets:

Best Validation Accuracy: ~98.38%.

Test Accuracy: ~99.64%.

📖 Usage
Data Preparation: The SMSCollectionDataset class handles tokenization using the BERT tokenizer and prepares input IDs and attention masks.

Training: Run the training loop; the script automatically saves the best_model_state.bin based on validation performance.
