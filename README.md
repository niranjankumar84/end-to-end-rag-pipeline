# 🤖 RAG Document Chatbot

A Retrieval-Augmented Generation (RAG) application that allows users to chat with PDF documents using Large Language Models (LLMs), LangChain, ChromaDB, and Sentence Transformers.

## 📌 Overview

This project implements a complete RAG pipeline:

1. Load PDF documents
2. Extract text from PDFs
3. Split text into chunks
4. Generate embeddings
5. Store embeddings in a vector database (ChromaDB)
6. Retrieve relevant chunks based on user queries
7. Generate context-aware responses using an LLM

The system enables users to ask questions about their documents and receive accurate answers grounded in the uploaded content.

---

## 🏗️ Architecture

PDF Documents
↓
Text Extraction
↓
Chunking
↓
Embeddings
↓
ChromaDB Vector Store
↓
Retriever
↓
LLM
↓
Answer Generation

---

## 🚀 Features

* PDF document ingestion
* Automatic text chunking
* Semantic search using embeddings
* Vector database storage with ChromaDB
* Context-aware answer generation
* LangChain integration
* Scalable RAG pipeline
* Fast document retrieval

---

## 🛠️ Tech Stack

* Python
* LangChain
* ChromaDB
* Sentence Transformers
* Hugging Face
* PyPDF
* FastAPI (optional)
* Streamlit (optional)

---

## 📂 Project Structure

```bash
rag-document-chatbot/
│
├── data/
│   └── pdfs/
│
├── vector_store/
│
├── src/
│   ├── document_loader.py
│   ├── text_splitter.py
│   ├── embedding_manager.py
│   ├── vector_store_manager.py
│   ├── retriever.py
│   └── rag_pipeline.py
│
├── app.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/rag-document-chatbot.git
cd rag-document-chatbot
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

```bash
python app.py
```

Or

```bash
uvicorn app:app --reload
```

---

## 📚 Learning Outcomes

Through this project, I learned:

* Retrieval-Augmented Generation (RAG)
* LangChain fundamentals
* Text chunking strategies
* Embedding generation
* Vector databases
* Semantic search
* Document retrieval systems
* LLM application development

---

## 🎯 Future Improvements

* Multi-document support
* Conversational memory
* Hybrid search
* Reranking
* Web interface
* Support for multiple file formats
* Production deployment

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome.

---

## ⭐ Support

If you found this project useful, consider giving it a star ⭐ on GitHub.

## 📧 Contact

Feel free to connect with me on LinkedIn and discuss AI, Machine Learning, and RAG systems.
