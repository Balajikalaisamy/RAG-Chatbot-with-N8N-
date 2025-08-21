# 🧠 RAG Chatbot with N8N + Qdrant + Ollama (Local Setup)

This project demonstrates a simple **Retrieval-Augmented Generation (RAG)** pipeline using the no-code automation tool **N8N**, integrated with **Qdrant** for vector search and **Ollama** for local LLM-based response generation. The entire setup runs locally for full control, privacy, and extensibility.

---

## 🚀 Features

- 🔍 Document ingestion and embedding  
- 🧠 Contextual retrieval using Qdrant vector DB  
- 🤖 Response generation via locally hosted Ollama model  
- 🔧 No-code orchestration using N8N  
- 🗂️ Google Drive integration for document uploads  

---

## 🛠️ Tech Stack

| Component        | Tool/Service              |
|------------------|---------------------------|
| Workflow Engine  | N8N (local instance)      |
| Embedding Model  | Python + Ollama           |
| Vector DB        | Qdrant (local instance)   |
| LLM              | Ollama (e.g., llama3)     |
| Chat Interface   | N8N Chat Trigger          |

---

## 📦 Prerequisites

- Docker (for Qdrant, Ollama, and N8N containers)

---
<img width="3838" height="1980" alt="image" src="https://github.com/user-attachments/assets/078fcb3c-0fdb-4faa-a91f-acc47c331acd" />

## 🔄 Workflow Breakdown

```mermaid
graph TD
    A[Google Drive Upload] --> B[Embedding Script]
    B --> C[Qdrant Vector DB]
    D[User Query] --> E[Query Qdrant]
    E --> F[Retrieve Top-k Context]
    F --> G[Ollama LLM Response]
    G --> H[Send Reply to User]
```

---

## 🧠 How RAG Works

- **Retrieval**: User query is embedded and matched against stored vectors in Qdrant  
- **Augmentation**: Top-k relevant chunks are retrieved and passed to Ollama  
- **Generation**: Ollama generates a context-aware response  
- **Delivery**: Response is sent back via the chat interface  

---

## 🧪 Sample Prompt

> **"Power BI FAQ, which provides a summary of common questions and answers related to Power BI. The output includes a brief description of the tool, its capabilities, and some example scenarios where it can be applied."**

---

## 📚 References

- [N8N Documentation](https://docs.n8n.io/)  
- [Qdrant Documentation](https://qdrant.tech/documentation/)  
- [Ollama](https://ollama.com/)  

