# RAG Web Scraper AI Agent

A small Streamlit application that scrapes a web page, splits its text into chunks, creates embeddings with Ollama, stores those embeddings in an in-memory vector store, and uses a local Llama model to answer questions from retrieved page content.

> **Project status:** This README documents the code currently present in the repository. This is a minimal, single-page RAG demonstration—not a production crawler or persistent knowledge-base service.

## Contents

- [How it works](#how-it-works)
- [Technology stack](#technology-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Start the application](#start-the-application)
- [How to use it](#how-to-use-it)
- [Configuration](#configuration)
- [Troubleshooting](#troubleshooting)
- [Current implementation notes and limitations](#current-implementation-notes-and-limitations)
- [Project structure](#project-structure)

## How it works

1. **URL input:** The user enters a web page URL in the Streamlit interface.
2. **Page loading:** LangChain's `SeleniumURLLoader` loads the page using Selenium.
3. **Text chunking:** `RecursiveCharacterTextSplitter` splits extracted documents into chunks of up to 1,000 characters, with 200 characters of overlap.
4. **Embedding:** Ollama's `llama3.1:8b` model is used through `OllamaEmbeddings` to convert chunks into vectors.
5. **In-memory indexing:** The vectors and documents are added to LangChain's `InMemoryVectorStore`.
6. **Retrieval:** A similarity search retrieves relevant chunks for the user's question.
7. **Answer generation:** A prompt containing the question and retrieved context is sent to the local `llama3.1:8b` model through `OllamaLLM`.
8. **Response:** Streamlit displays the question and generated answer.

```text
User
  |
  v
Streamlit UI (URL + question)
  |
  v
SeleniumURLLoader
  |
  v
Extracted page documents
  |
  v
RecursiveCharacterTextSplitter
  |
  v
Ollama Embeddings (llama3.1:8b)
  |
  v
InMemoryVectorStore
  |
  +---- Similarity search <---- User question
  |             |
  |             v
  |       Retrieved chunks
  |             |
  +-------------+
                v
       Prompt + Ollama LLM
                |
                v
          Answer in UI
```
![RAG Web Scrapper Architecture](Screenshots/flowDiagram.png)

## Technology stack

| Component | Library / technology | Role |
|---|---|---|
| User interface | Streamlit | URL input and chat interface |
| Web extraction | Selenium, LangChain `SeleniumURLLoader` | Loads and extracts page content |
| Text splitting | LangChain `RecursiveCharacterTextSplitter` | Creates overlapping chunks |
| Embeddings | Ollama `OllamaEmbeddings` | Converts chunks into vectors |
| Vector store | LangChain `InMemoryVectorStore` | Stores vectors in application memory |
| Language model | Ollama `OllamaLLM` | Generates answers from retrieved context |
| Prompt orchestration | LangChain `ChatPromptTemplate` | Combines question and retrieved context |

The model name is hard-coded in `ai_scraper.py`:

```python
MODEL_NAME = "llama3.1:8b"
```

The same model name is used for embeddings and text generation in the current implementation.

## [Installation & How-to-use Guide](Install-Run-Guide.md)

## Project structure

The relevant files referenced by the project are:

```text
RAG-Web-Scraper/
├── ai_scraper.py       # Streamlit UI and RAG workflow
├── requirements.txt    # Python dependencies
├── README.md           # Project documentation
└── Screenshots/
    ├── flowDiagram.png # Architecture diagram referenced by the original README
    └── success.png     # Example application screenshot referenced by the original README
```

The screenshot directory is referenced by the original README. Confirm those files are present in your local checkout if you want to view them.

## References

- [Repository: AI-Agents-Projects / RAG-Web-Scraper](https://github.com/Le4kno3/AI-Agents-Projects/tree/main/RAG-Web-Scraper)
- [Ollama downloads and installation](https://ollama.com/download)
- [Ollama model library](https://ollama.com/library)
- [Streamlit documentation](https://docs.streamlit.io/)
- [LangChain documentation](https://python.langchain.com/docs/introduction/)
