## Installation & How-to-use Guide

## Prerequisites

- **Python:** Python 3.10 or later is a practical starting point. The repository does not declare a tested Python version.
- **Ollama:** Install from [https://ollama.com/download](https://ollama.com/download).
- **Model:** Download the model used by the code:
  ```bash
  ollama pull llama3.1:8b
  ```
- **Browser:** Install Google Chrome. Selenium must be able to locate or obtain a compatible ChromeDriver. If automatic driver management cannot do so, install/configure a compatible driver.
- **Internet access:** Needed to retrieve the target page and initially download packages and the Ollama model.

The current source does not require an OpenAI, Gemini, or other hosted LLM API key. The model runs locally through Ollama.


### 1. Clone the repository

```bash
git clone https://github.com/Le4kno3/AI-Agents-Projects.git
cd AI-Agents-Projects/RAG-Web-Scraper
```

If you already downloaded the repository, change into its `RAG-Web-Scraper` directory.

### 2. Create and activate a virtual environment

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -3 -m venv .venv
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, use an appropriate execution-policy setting for your environment, or activate from Command Prompt:

```bat
.venv\Scripts\activate.bat
```

### 3. Install Python dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

**Important dependency note:** `ai_scraper.py` imports `RecursiveCharacterTextSplitter` from `langchain_text_splitters`, but `requirements.txt` does not list `langchain-text-splitters` explicitly. Install it if it was not installed as a transitive dependency:

```bash
pip install langchain-text-splitters
```

For a reproducible environment, add `langchain-text-splitters` to `requirements.txt` and pin compatible package versions after validating them together.

### 4. Install and start Ollama

Install Ollama using the instructions for your operating system at [ollama.com](https://ollama.com/).

Download the model:

```bash
ollama pull llama3.1:8b
```

Confirm it is available:

```bash
ollama list
```

Make sure the Ollama service is running before starting Streamlit. If it is not already running as a background service, start it in a separate terminal:

```bash
ollama serve
```

Keep that terminal open while using the application.

### 5. Check browser setup

The project uses Selenium to load pages. Make sure Chrome is installed and Selenium can obtain/use a compatible ChromeDriver. If automatic driver management fails, install a compatible driver and make it available on your system `PATH`.

## Start the application

From the `RAG-Web-Scraper` directory, with the virtual environment activated and Ollama running:

```bash
streamlit run ai_scraper.py
```

Streamlit normally prints a local address, commonly:

```text
http://localhost:8501
```

Open the address shown in your terminal. To stop the application, press `Ctrl+C` in the terminal running Streamlit.

## How to use it

1. Start Ollama and confirm `llama3.1:8b` is installed.
2. Start the application using `streamlit run ai_scraper.py`.
3. In the **AI Crawler** page, enter a complete, publicly accessible URL in **Enter URL**, including the scheme, for example `https://example.com`.
4. Wait for Selenium to load the page and for the application to split, embed, and index its content. Processing time depends on the page, browser startup, and local machine.
5. Enter a question in the chat input, for example:
   - `What is this website about?`
   - `Summarize the main topics on this page.`
   - `What products or services are described?`
6. Read the answer displayed in the chat area.
7. To ask about another page, enter its URL and allow the page to be processed.

The prompt in the current code instructs the model to answer in no more than three sentences and to say it does not know when the retrieved context does not contain the answer.

## Configuration

| Setting | Current value | Defined in |
|---|---|---|
| LLM / embedding model | `llama3.1:8b` | `ai_scraper.py`, `MODEL_NAME` |
| Chunk size | `1000` characters | `split_text()` |
| Chunk overlap | `200` characters | `split_text()` |
| Vector store | `InMemoryVectorStore` | `ai_scraper.py` |
| Retrieval | Similarity search | `retrieve_docs()` |
| Answer-length instruction | Maximum three sentences | Prompt template in `ai_scraper.py` |

The model must be available locally in Ollama under the exact name configured in `MODEL_NAME`. If you change the model, pull it first with Ollama and update the code accordingly.

### The application is slow

Page loading, embedding generation, and LLM inference run as part of the application workflow. The `llama3.1:8b` model may require substantial RAM and compute resources. A smaller model could be evaluated, but update `MODEL_NAME` and verify that the selected model works for both embeddings and generation in this LangChain/Ollama setup.

# Success Screenshot
![RAG Web Scrapper AI Agent Screenshot](Screenshots/success.png)