# Rule-Based Chatbots to AI Agents

This repository contains my hands-on practice while learning different concepts in AI development. It documents my progression from basic rule-based chatbots to LLM-powered applications, Retrieval-Augmented Generation (RAG), and AI agents.

The repository includes experiments, practice scripts, notebooks, and workshop starter code that I worked on and extended while learning.

## Learning Progression

### 1. Rule-Based Chatbot

Started with a basic customer-support chatbot using Python, Streamlit, and regular expressions.

- Identified user queries using predefined patterns.
- Returned predefined responses for common questions.
- Handled topics such as greetings, order status, shipping, returns, and payment methods.
- Maintained conversation history using Streamlit session state.

**Concepts explored:** Rule-based conversation flow, regex pattern matching, conditional logic, and chat history.

### 2. Gemini-Powered Chatbot

Extended the chatbot approach by integrating Google's Gemini model.

- Used the Google GenAI SDK to generate responses.
- Added system instructions containing store policies and chatbot behaviour.
- Maintained conversation history across interactions.
- Restricted responses to the customer-support domain through instructions.

**Concepts explored:** LLM integration, prompt engineering, system instructions, and conversational context.

### 3. RAG — Stage 1

Moved from answering questions using general model knowledge to answering questions using information from PDF documents.

Implemented a basic RAG pipeline:

1. Extracted text from PDF documents using PyPDF.
2. Split the extracted text into smaller chunks.
3. Generated embeddings using `sentence-transformers/all-MiniLM-L6-v2`.
4. Stored embeddings in ChromaDB.
5. Retrieved relevant chunks for a user's question.
6. Passed the retrieved context to Gemini to generate an answer.

Also created a Streamlit interface to interact with the RAG pipeline and inspect retrieved chunks.

**Concepts explored:** Document ingestion, text chunking, embeddings, vector databases, semantic retrieval, and context-grounded generation.

### 4. RAG — Stage 2

Experimented with improving retrieval beyond basic vector similarity search.

Explored a hybrid retrieval pipeline involving:

- Vector search using ChromaDB.
- Keyword-based retrieval using BM25.
- Query expansion using Gemini.
- Reranking using Cohere's reranking model.
- Context construction and answer generation using Gemini.

Also included a golden question dataset and a separate evaluation script to explore RAG evaluation using RAGAS metrics.

**Concepts explored:** Hybrid search, BM25, query expansion, reranking, retrieval pipelines, and RAG evaluation.

*Note: The evaluation script represents an evaluation experiment; its integration with the current RAG pipeline may require further work.*

### 5. Chunking Strategies

Practised different ways of splitting documents before embedding and retrieval.

The experiments include:

- Fixed-length chunking.
- Recursive character splitting.
- Recursive splitting with custom separators.
- Semantic chunking using embeddings and LangChain's `SemanticChunker`.

Used PDF documents to observe how different chunking approaches divide content.

**Concepts explored:** Chunk size, overlap, separators, semantic boundaries, and their role in document retrieval.

### 6. AI Agents and LangGraph

Explored AI agent development through workshop exercises.

The `Agents` directory contains starter code provided during a workshop, which I used as a starting point to build on and experiment with.

The exercises include projects related to:

- Beginner-level agent concepts.
- Podcast generation.
- Podcast-related workflows using LangGraph.

**Concepts explored:** AI agents, agent workflows, LangGraph, and building on existing starter implementations.

## Repository Structure

```text
.
├── Agents/
│   ├── begginer/
│   ├── podcaster/
│   └── podcaster-langgraph/
│
├── RAGstage1/
│   ├── rag.py
│   └── streamlit_app.py
│
├── RAGstage2/
│   ├── rag.py
│   ├── evaluationRAG.py
│   ├── golden_dataset.csv
│   └── config/
│
├── chatbots/
│   ├── Rulebased.py
│   └── geminiresponse.py
│
├── chunkingPractise/
│   ├── chunking_demo.py
│   └── chunking_strategies.ipynb
│
└── documents/
    └── PDF practice documents
```

## Technologies and Libraries

- **Language:** Python
- **UI:** Streamlit
- **LLMs:** Google Gemini
- **Embeddings:** Sentence Transformers
- **Vector Database:** ChromaDB
- **Retrieval:** BM25, semantic search
- **Reranking:** Cohere
- **Document Processing:** PyPDF
- **Text Splitting:** LangChain
- **Evaluation:** RAGAS
- **Agent Workflows:** LangGraph

## Purpose

This repository is a record of my practical learning and experimentation with AI application development.

It reflects how I explored different approaches, starting with simple chatbot logic, moving towards LLM-based applications and RAG pipelines, and then experimenting with AI agents and workflow orchestration.

The code is maintained as a learning workspace, so not every experiment or script represents a finished or production-ready implementation.
