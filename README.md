# T5 Text Summarization Application

An abstractive text summarization application built using a fine-tuned **T5 Transformer model**, **FastAPI**, and **HTML, CSS, and JavaScript**.

The application takes a conversation or text as input and generates a shorter, meaningful summary using a trained T5-small model.

## Project Overview

This project explores the application of Natural Language Processing (NLP) and Transformer-based models to automatic text summarization.

The T5-small model was fine-tuned using the SAMSum conversational summarization dataset. The trained model is integrated into a FastAPI backend and connected to a simple web-based user interface.

## Features

- Abstractive text summarization using a fine-tuned T5-small model.
- FastAPI backend for handling summarization requests.
- Simple and user-friendly web interface.
- Tokenization and text generation using Hugging Face Transformers.
- Local model inference.

## Technologies Used

- **Programming Language:** Python
- **Deep Learning:** PyTorch
- **NLP & Transformers:** Hugging Face Transformers, T5
- **Backend:** FastAPI, Uvicorn
- **Frontend:** HTML, CSS, JavaScript
- **Tokenizer:** SentencePiece

## Project Structure

```text
Text-Summarizer-Using-T5/
│
├── app.py
├── index.html
├── requirements.txt
├── .gitignore
├── README.md
│
└── saved_summary_model/
    ├── config.json
    ├── generation_config.json
    ├── model.safetensors
    ├── tokenizer.json
    ├── tokenizer_config.json
    └── spiece.model
```

**Note:** The trained model folder is excluded from this GitHub repository because of its large file size. It must be downloaded separately before running the application.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/SaeedaAiyub/Text-Summarizer-Using-T5.git
```

### 2. Navigate to the project directory

```bash
cd Text-Summarizer-Using-T5
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Download the trained model

Download the fine-tuned model files and place them inside a folder named `saved_summary_model` in the project root.

The folder should contain the model weights, configuration files, and tokenizer files.

### 6. Run the application

```bash
uvicorn app:app --reload
```

Open the application in your browser:

```text
http://127.0.0.1:8000
```

## API Endpoint

The application provides a summarization endpoint:

**POST** `/summarize/`

Example request:

```json
{
    "dialogue": "Enter your conversation or text here."
}
```

Example response:

```json
{
    "summary": "Generated summary appears here."
}
```

## Learning Outcomes

Through this project, I explored:

- Transformer architecture and the T5 model.
- Fine-tuning a pretrained language model.
- Text preprocessing and tokenization.
- Integrating a trained NLP model with FastAPI.
- Connecting a Python backend to a web-based frontend.
- Deploying a machine learning application locally.

## Acknowledgements

- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [T5: Text-to-Text Transfer Transformer](https://huggingface.co/google-t5/t5-small)
- [SAMSum Dataset](https://huggingface.co/datasets/Samsung/samsum)

---

**Developed as a Natural Language Processing and Transformer-based text summarization project.**