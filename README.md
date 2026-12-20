# AI Concepts Practice (Learning Demos for Training)

A collection of hands-on demos and experiments I built during a freelance AI training engagement to help students move from **concepts -> runnable code -> RAG/agent experiments**.

> **Portfolio note:** This is a supporting learning repo (demos/experiments), not a single production product.  
> For polished, end-to-end portfolio projects, see: **SATCOM NGP RAG Assistant**, **AI E-Commerce Support Agent**, and **Local Inference Benchmarking**.
> https://github.com/Sivasindhuja/RAG
> 
> https://github.com/Sivasindhuja/Local_Inference_Benchmarking
> 
> Freelance case study/write-up: https://docs.google.com/document/d/1ni_99lKSc-I8X-PUXILoDGBUVYZ4NQwRftbzOR2NKG8/edit?usp=sharing

---

## Why I Built This

Students often understand AI concepts conceptually but struggle to connect them to working implementations. I built this repo as a progressive set of runnable demos the trainer could use in sessions and students could extend.

## Who Used It

- **Trainer:** live demos during/after concept explanation
- **Students:** starting point to run, modify, break, and build their own mini-projects


## Learning Progression (What’s Inside)

### 1. Rule-Based Chatbot (`chatbots/Rulebased.py`)

**Goal:** show baseline chatbot logic before LLMs.  
**Concepts:** regex intent matching, rule routing, Streamlit session state, deterministic responses.

### 2. Gemini-Powered Chatbot (`chatbots/geminiresponse.py`)

**Goal:** show LLM-based response generation with guardrails.  
**Concepts:** Gemini SDK integration, system instructions, conversation history, domain restriction.

### 3. RAG — Stage 1 (`RAGstage1/`)

**Goal:** move from “model knows” to “model answers from provided docs”.  
**Pipeline:** PDF load -> chunk -> embeddings (`all-MiniLM-L6-v2`) -> ChromaDB -> retrieve -> Gemini answer.  
**UI:** Streamlit app for asking questions and inspecting retrieved chunks.

### 4. RAG — Stage 2 (`RAGstage2/`)

**Goal:** experiment with retrieval quality improvements.  
**Experiments:** hybrid retrieval (vector + BM25), query expansion, reranking (Cohere), context construction, RAGAS evaluation script.  
**Note:** Some parts are experimental and may require cleanup/config alignment.

### 5. Chunking Strategies (`chunkingPractise/`)

**Goal:** demonstrate how chunking affects retrieval.  
**Includes:** fixed-size, recursive, custom separators, semantic chunking.

### 6. Agents / LangGraph (`Agents/`)

**Goal:** introduce agent/workflow patterns.  
**Note:**  Contains workshop starter code that I kept as part of my learning/practice during the training engagement. I did not modify this workshop code; it is included for reference, not as my original implementation.


## Repository Structure

```text
.
├── Agents/                  # Agent/LangGraph workshop starters + experiments
├── RAGstage1/               # Basic RAG pipeline + Streamlit UI
├── RAGstage2/               # Hybrid retrieval / reranking / eval experiments
├── chatbots/                # Rule-based and Gemini chatbot demos
├── chunkingPractise/        # Chunking strategy demos/notebook
└── documents/               # Practice PDFs
```

## Setup (Local)

This repo contains multiple demos; each folder may have different dependencies.

### Prerequisites

- Python 3.10+ (recommended)
- API keys for demos you run (e.g., Gemini, Cohere) as needed

### Basic Setup

```bash
git clone https://github.com/Sivasindhuja/ai-concepts-practice.git
cd ai-concepts-practice
python -m venv .venv

# activate venv
pip install -r requirements.txt  # if present
```

If there is no single `requirements.txt`, install per demo:

```bash
pip install streamlit python-dotenv pypdf sentence-transformers chromadb google-genai langchain rank-bm25 cohere ragas
```

<!-- Replace with exact deps you actually used. -->

### Environment Variables (`.env`)

```env
GEMINI_API_KEY=your_key_here
COHERE_API_KEY=your_key_here   # only for reranking demo
```

## How to Run (Examples)

```bash
# Rule-based chatbot
streamlit run chatbots/Rulebased.py

# Gemini chatbot
streamlit run chatbots/geminiresponse.py

# RAG Stage 1 UI
streamlit run RAGstage1/streamlit_app.py
```

<!-- Add exact commands for RAGstage2 / agents if you want them showcased -->

## What This Repo Demonstrates (for Interviewers)

- Progression from deterministic systems -> LLM apps -> RAG -> agent workflows
- Practical understanding of chunking/retrieval trade-offs
- Ability to build runnable teaching demos, not just slides
- Experiment mindset (including partial/iterative work)

## Limitations / Honesty Notes

- This is a learning/demo workspace, not a production system.
- Some experiments (especially RAG stage 2 / agents) may be incomplete or require cleanup.
- The `Agents/` folder includes workshop starter code used as a base.
- No unified test suite or standardized evaluation across all demos.

## Next Improvements (if I productionize this repo)

- Add per-folder `requirements.txt` and one-command run scripts
- Add a small eval dataset for RAG demos
- Add screenshots/GIFs for each demo
- Separate “workshop starter” vs “my implementation” clearly

## My Role

I built and organized these demos for a freelance AI training engagement (except where noted, e.g., workshop starter code), and used them to teach practical AI implementation concepts.
