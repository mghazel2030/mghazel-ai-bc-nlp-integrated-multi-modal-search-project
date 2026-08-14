# Lesson 13 -- Multimodal Semantic Image Search with OpenAI, ChromaDB and Streamlit

**Mohsen Ghazel | August 2026**

## Overview

This repository contains is a complete, well-documented Jupyter Notebook tutorial demonstrating a complete semantic image retrieval pipeline using OpenAI Embeddings, ChromaDB, and Streamlit.

The project illustrates how natural-language queries are converted into embedding vectors and compared against stored image-description
embeddings to retrieve semantically relevant image records.

## Features

-   OpenAI Embeddings API integration
-   Embedding model selection
-   Cosine similarity
-   Manual semantic search
-   ChromaDB persistent vector database
-   Token counting with tiktoken
-   Cost estimation example
-   Streamlit application architecture
-   Secure API key handling
-   Production-oriented error handling

## Repository Structure

``` text
.
├── assets
|__ nlp_integrated_multi_modal_project.ipynb
├── README.md
├── requirements.txt

```

## Learning Objectives

-   Understand semantic embeddings
-   Build a semantic retrieval pipeline
-   Compare embedding models
-   Store vectors in ChromaDB
-   Query using semantic similarity
-   Connect the backend to Streamlit

## Technology Stack

  Technology   Purpose
  ------------ ----------------------
  Python       Core language
  OpenAI API   Embedding generation
  ChromaDB     Vector database
  Streamlit    Web interface
  NumPy        Numerical computing
  Pandas       Data analysis
  Matplotlib   Visualization
  tiktoken     Token counting

## Installation

``` bash
python -m venv .venv
```

Activate the environment and install:

``` bash
pip install -r requirements.txt
```

## Configure the API Key

Linux/macOS

``` bash
export OPENAI_API_KEY="your_key_here"
```

Windows PowerShell

``` powershell
setx OPENAI_API_KEY "your_key_here"
```

Alternatively, configure Streamlit Secrets for deployment.

## Running the Notebook

``` bash
jupyter notebook
```

Open:

    nlp_integrated_multi_modal_project.ipynb

## Running the Streamlit Application

``` bash
streamlit run app.py
```

## Semantic Search Pipeline

``` text
User Query
    ↓
OpenAI Embedding
    ↓
Query Vector
    ↓
ChromaDB
    ↓
Nearest Neighbors
    ↓
Image Metadata
    ↓
Streamlit UI
```

## Production Best Practices

-   Never hard-code API keys.
-   Persist embeddings.
-   Store metadata with vectors.
-   Validate user input.
-   Handle API exceptions.
-   Monitor token usage and cost.

## Future Improvements

-   CLIP-style image embeddings
-   Larger datasets
-   Hybrid keyword + vector search
-   Metadata filtering
-   Retrieval evaluation metrics
-   Docker deployment
-   Cloud-hosted vector database

## References

-   *Lesson 11 Overview*, AI Builders Bootcamp, course handout.
-   OpenAI Embeddings API documentation
-   ChromaDB documentation
-   Streamlit documentation
-   tiktoken documentation

## License

Educational use.
