# Usage Guide

## Overview
This repository contains a hybrid log classification system that combines:
- Regex-based classification for simple structured logs
- Sentence Transformer embeddings + Logistic Regression for complex logs
- LLM-based classification for `LegacyCRM` logs via Groq

## Setup
1. Open a terminal in the project folder:
   ```powershell
   cd "h:\...\PROJECT"
   ```
2. Activate your Python environment:
   ```powershell
   .\venv\Scripts\activate
   ```
3. Install required packages:
   ```powershell
   pip install -r requirments.txt
   ```
4. Add your Groq API key to the `.env` file:
   ```text
   GROQ_API_KEY=your_real_key_here
   ```

## Running the classifier script
Use the main script to classify logs from a CSV file:

```powershell
python classify.py
```

This script reads data, classifies logs, and writes the output to `resources/output.csv`.

## Running the API server
Start the FastAPI server to classify logs via HTTP requests:

```powershell
uvicorn server:app --reload
```

Then open:
- `http://127.0.0.1:8000/`
- `http://127.0.0.1:8000/docs`

## Input requirements
The CSV file used for classification must include:
- `source`
- `log_message`

The output will include an added `target_label` column.

## Notes
- Use `models/log_classifier.joblib` or the saved model file in the `models/` folder.
- If you do not use Groq, `LegacyCRM` logs may not classify correctly in the LLM path.
- The `.gitignore` file excludes environment files, VS Code settings, temporary outputs, and extra Markdown drafts.

## Helpful files
- `README.md` – project description and setup details
- `classify.py` – core log routing and classification logic
- `server.py` – FastAPI server for CSV uploads
- `processor_ragex.py` – regex classifier
- `processor_bert.py` – BERT embedding classifier
- `processor_llm.py` – LLM classifier
