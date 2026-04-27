```markdown
# 🧠 Agentic RAG System for Meeting Transcript Analysis

---

## 🚀 Overview

This project implements a **production-ready Agentic RAG (Retrieval-Augmented Generation) system** designed to process meeting transcripts and generate intelligent insights such as:

- 📌 Executive Summary  
- 🤝 Key Decisions  
- 🚀 Action Items (with owners & deadlines)  
- 🔍 Query-based answers with citations  

The system ensures **high accuracy, minimal hallucination, and traceable outputs** using a Supervisor + Tools architecture.

---

## 🎯 Key Features

- ✅ Agentic AI (LangGraph-based Supervisor)
- ✅ Hybrid Search (Dense + Sparse retrieval)
- ✅ FlashRank Reranking (high precision retrieval)
- ✅ Strict Anti-Hallucination Prompting
- ✅ Streamlit UI for interaction
- ✅ Source-based citation for every response
- ✅ Local embeddings (FastEmbed – no API cost)

---

## 🏗️ Architecture

```

User Query / PDF
→ Ingestion
→ Chunking
→ Embeddings
→ Vector DB
→ Supervisor Agent
→ Retrieval Tools
→ LLM
→ Final Answer

```

---

## ⚙️ Tech Stack

| Component | Technology |
|----------|-----------|
| Orchestration | LangGraph |
| LLM | Llama 3 (Groq API) |
| Vector DB | Chroma |
| Embeddings | FastEmbed |
| Sparse Search | BM25 |
| Reranking | FlashRank |
| UI | Streamlit |
| Language | Python |

---

## 📂 Project Structure

```

agentic_meeting_rag/
│
├── app/
│   ├── agent.py
│   ├── config.py
│   ├── ingestion.py
│   ├── tools.py
│   ├── evaluation.py
│
├── chroma_db/
├── bm25_store/
├── data/
├── .env
├── requirements.txt
├── streamlit_app.py

````

---

## 🔍 How It Works

1. 📥 Upload meeting transcripts  
2. 🧩 Documents are chunked and embedded  
3. 🔍 Hybrid search retrieves relevant content  
4. ⚡ FlashRank filters best chunks  
5. 🧠 Supervisor agent decides tool usage  
6. 🤖 LLM generates grounded response  
7. 📌 Output includes citations  

---

## 🧪 Example Queries

- "What decisions were made in the meeting?"
- "List all action items with deadlines"
- "Who is responsible for UI tasks?"
- "Summarize the meeting"

---

## 📊 Evaluation Metrics

- Context Precision  
- Context Recall  
- Faithfulness  
- Answer Relevance  
- Latency  

---

## ⚠️ Challenges & Solutions

| Challenge | Solution |
|----------|---------|
| Hallucination | Strict prompt control |
| Duplicate data | SHA-256 hashing |
| Poor retrieval | Hybrid search |
| Noise | Reranking |

---

## 💻 Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/agentic_meeting_rag.git
cd agentic_meeting_rag
````

### 2️⃣ Create Virtual Environment

```bash
python -m venv venv
venv\Scripts\activate
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Setup Environment Variables

Create a `.env` file:

```env
GROQ_API_KEY=your_api_key_here
```

---

## ▶️ Run the Application

```bash
streamlit run streamlit_app.py
```

---

## 🖥️ UI Interface

![UI Screenshot](https://github.com/user-attachments/assets/f7b4bc0c-9828-4e1c-ae6c-1374c9473e53)

---

## 📊 Output Example

![Output 1](https://github.com/user-attachments/assets/3d3ffdd4-19f2-4350-9e08-21347d308446)

![Output 2](https://github.com/user-attachments/assets/132a9320-8a41-409b-a0f1-a9c1c874b5a9)

---

## 🔮 Future Improvements

* Graph RAG integration
* Multi-user support
* Real-time streaming
* Audio/video transcript ingestion

---

## 🏁 Conclusion

This system provides a **robust, scalable, and intelligent solution** for analyzing meeting transcripts. By combining **Agentic AI + Hybrid Retrieval + Strict Grounding**, it delivers **reliable and production-ready results**.

---
