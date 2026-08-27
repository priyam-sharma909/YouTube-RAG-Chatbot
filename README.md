# 🎥 YouTube RAG Chatbot

A Retrieval-Augmented Generation (RAG) based chatbot that allows users to ask questions about the content of a YouTube video.

Instead of sending the entire video transcript directly to an LLM, this project first extracts and processes the transcript, converts the text into vector embeddings, stores those embeddings in a FAISS vector database, and retrieves only the most relevant pieces of information for each user query.

The retrieved context is then provided to a Large Language Model (LLM) to generate a relevant and context-aware response.

---

## 🚀 Project Overview

Large language models can generate impressive responses, but they do not automatically have access to the content of a specific YouTube video.

This project solves that problem using a **Retrieval-Augmented Generation pipeline**.

The application follows these steps:

```text
YouTube Video
      │
      ▼
Extract Transcript
      │
      ▼
Split Transcript into Chunks
      │
      ▼
Generate Embeddings
      │
      ▼
Store Embeddings in FAISS
      │
      ▼
User Question
      │
      ▼
Similarity Search
      │
      ▼
Retrieve Relevant Chunks
      │
      ▼
Construct Prompt
      │
      ▼
Groq LLM
      │
      ▼
Generate Answer
