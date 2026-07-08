# 🤖 PDF RAG Chatbot

A **Retrieval-Augmented Generation (RAG)** app that lets you upload a PDF (e.g. a machine learning textbook), ask natural-language questions about it, and get context-aware answers grounded in the document — powered by **OpenAI GPT-4** and **ChromaDB**.

## 🔍 How It Works

1. **Upload a PDF** through the Streamlit UI
2. The PDF is parsed and **chunked** into overlapping text segments (`PyPDF2`)
3. Each chunk is embedded and stored in a local **ChromaDB** vector store (OpenAI embeddings)
4. When you ask a question, the app retrieves the most relevant chunks and passes them to **GPT-4** as context
5. GPT-4 generates an answer grounded in the retrieved content, with source chunks shown in the sidebar

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge)

## 📂 Files

| File | Description |
|---|---|
| `real_stremlit.py` | Streamlit web app — upload a PDF and chat with it in the browser |
| `simple_rag.py` | Command-line version of the same RAG pipeline |
| `requirements.txt` | Python dependencies |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/jayharbola8/rag_project_ai.git
cd rag_project_ai
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set your OpenAI API key

Create a `.env` file in the root directory:

```
OPENAI_API_KEY=your_openai_key_here
```

### 4. Run the web app

```bash
streamlit run real_stremlit.py
```

Then open the local URL Streamlit prints, upload a PDF, and start asking questions like:

- "What is supervised learning?"
- "Explain overfitting."

### Or run the CLI version

```bash
python simple_rag.py
```

## ⚠️ Notes

- Requires a valid **OpenAI API key** (usage is billed by OpenAI based on tokens processed).
- The vector store persists locally under `./db/chroma` — delete that folder to reset the index between different PDFs.
