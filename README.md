# Medicine & Symptoms Information Assistant

A safe, factual healthcare information system using Retrieval-Augmented Generation (RAG).

## Features
- **Document Upload**: Upload medical PDFs (e.g., drug info sheets).
- **RAG Pipeline**: Retrieves relevant information from uploaded documents.
- **Safe Answers**: LLM answers based *only* on retrieved context, avoiding medical advice.
- **Source Citations**: Shows exactly where the information came from.

## Setup

1.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Install Ollama**:
    - Download and install [Ollama](https://ollama.com/).
    - Pull a model (e.g., Llama 3):
        ```bash
        ollama pull llama3
        ```
    - Start the Ollama server:
        ```bash
        ollama serve
        ```

3.  **Run the App**:
    ```bash
    streamlit run app.py
    ```

## Usage
1.  Open the app in your browser (usually `http://localhost:8501`).
2.  Upload a PDF in the sidebar.
3.  Click "Process PDF".
4.  Ask a question in the chat box.
5.  View the answer and retrieved sources.

## Architecture
- **Frontend**: Streamlit
- **Embeddings**: SentenceTransformers (`all-MiniLM-L6-v2`)
- **Vector Store**: ChromaDB
- **LLM**: Ollama (Llama 3 / Mistral / Gemma)
