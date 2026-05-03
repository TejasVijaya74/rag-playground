# Retrieval-Augmented Generation (RAG) Pipeline Notebook

This Google Colab notebook demonstrates a complete RAG pipeline for querying PDF documents using a Large Language Model (LLM).

## RAG Pipeline
<img width="1680" height="936" alt="image" src="https://github.com/user-attachments/assets/9419ec46-3c1c-4e76-be2a-e556224b81e7" />


## Features

-   **Document Loading:** Ingests PDF documents from a specified directory.
-   **Text Chunking:** Splits large documents into smaller, manageable chunks.
-   **Embedding Generation:** Converts text chunks into numerical vectors using `SentenceTransformer`.
-   **Vector Store:** Utilizes `ChromaDB` for efficient storage and retrieval of document embeddings.
-   **LLM Integration:** Integrates with Groq's Chat API (`llama-3.3-70b-versatile`) for natural language generation.
-   **Secure API Key Handling:** Uses Colab's `userdata` for secure API key management.

## Setup and Usage

1.  **Open in Google Colab:** Open this notebook in Google Colab.
2.  **Install Dependencies:** Run the first code cell to install all required Python libraries.
3.  **Upload PDFs:** Create a `data/pdfs` directory (if it doesn't exist) and upload your PDF documents to it. 
4.  **Configure API Key:**
    *   Click on the 'key' icon in the left panel of Colab.
    *   Click 'Add a new secret'.
    *   Name the secret `GROQ_API_KEY` and paste your Groq API key as its value.
5.  **Run All Cells:** Execute all cells sequentially. The pipeline will:
    *   Load and process your PDFs.
    *   Generate and store embeddings in the vector database.
    *   Initialize the LLM.
    *   Allow you to ask questions, which the LLM will answer based on the retrieved context from your PDFs.

## Example Queries

The notebook includes examples of how to query the RAG pipeline with questions relevant to the loaded documents.
