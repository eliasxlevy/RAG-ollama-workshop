# rag-ollama-workshop

A local PDF-based RAG chatbot using Ollama, sentence-transformers (CPU), and Chroma.

## What you will build

You will run a fully local Retrieval-Augmented Generation (RAG) workflow:
- Ingest PDFs from `./data`
- Extract and chunk text
- Compute local embeddings on CPU
- Index chunks in Chroma
- Retrieve relevant chunks for a question
- Generate cited answers with a local Ollama model

This workshop is designed to run on Linux, Mac, and Windows.

## Repository layout

- `README.md`
- `requirements.txt`
- `RAG_Ollama_Workshop.ipynb`
- `data/*.pdf`

## Quickstart

1. Install Ollama

	Download and install Ollama from https://ollama.com/download

2. Pull the workshop model

	```bash
	ollama pull llama3.2:3b
	```

3. Create a Python environment and install dependencies

	**Linux (bash):**
	```bash
	python3 -m venv .venv
	source .venv/bin/activate
	pip install -r requirements.txt
	```

	**Windows (PowerShell):**
	```powershell
	py -m venv .venv
	.\.venv\Scripts\Activate.ps1
	pip install -r requirements.txt
	```

	**Mac (zsh/bash):**
	```bash
	python3 -m venv .venv
	source .venv/bin/activate
	pip install -r requirements.txt
	```

4. Put PDFs in `./data`

	- Add at least one PDF
	- Align retrieval/ranking config to make sense with # of documents

5. Launch Jupyter and open the notebook

	```bash
	jupyter notebook
	```

	Open `RAG_Ollama_Workshop.ipynb` and run cells top-to-bottom.