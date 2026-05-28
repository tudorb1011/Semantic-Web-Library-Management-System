# Semantic Web Library Management System

## Student
- **Balba Tudor-Neculai** — Full Stack: Backend, Frontend, Ontology, SPARQL, AI/RAG Chatbot

**Group:** 1241 EA

**GitHub Repository:** https://github.com/Pica-Eduard-Ionut/SW-HW2

> **Note:** The Google AI Studio API key is not committed to the repository. It must be set as an environment variable `GOOGLE_AI_KEY` before running the application. In IntelliJ: Run → Edit Configurations → Environment variables → add `GOOGLE_AI_KEY=your_key_here`. The `.env.local` file (if used) is ignored by git.

---

# Project Overview

This project is a **Semantic Web Library Management System** developed using:

- Java Spring Boot
- Apache Jena
- RDF/XML
- OWL Ontology
- SPARQL
- Thymeleaf
- AI/RAG Chatbot
- ChromaDB / FAISS
- OpenAI API / Google AI Studio

The application allows users to manage books stored in RDF format, visualize RDF graphs, execute SPARQL queries, and interact with an intelligent chatbot powered by Retrieval-Augmented Generation (RAG).

---

# Technologies Used

## Backend
- Java Spring Boot
- Apache Jena
- REST API
- RDF/XML Processing
- SPARQL Query Engine

## Frontend
- Thymeleaf Templates
- HTML/CSS/JavaScript
- RDF Graph Visualization
- Floating Chatbot Widget

## AI / RAG
- Google AI Studio (Gemini) — LLM for chat responses
- TF-IDF Vector Store (Java, in-memory) — document vectorization + cosine similarity search
- RDF/XML chunking into book text documents
- Retrieval-Augmented Generation (RAG) pipeline
- Context-aware conversation starters

---


# Application Features

- RDF/XML book storage
- Apache Jena RDF processing
- SPARQL querying
- OWL ontology support
- RDF graph visualization
- REST API integration
- Book management system
- AI-powered semantic chatbot
- Context-aware recommendations
- Vector similarity search

---

# Project Structure

```bash
homework/
└── src/main/
    ├── java/com/example/homework/
    │   ├── controllers/
    │   │   ├── ApiController.java       # Book CRUD endpoints
    │   │   └── ChatController.java      # RAG chat endpoints
    │   ├── services/
    │   │   ├── BookService.java         # Jena RDF CRUD
    │   │   ├── RagService.java          # TF-IDF vector store + retrieval
    │   │   └── GoogleAiClient.java      # Gemini LLM integration
    │   └── models/
    │       ├── Book.java
    │       ├── VectorEntry.java
    │       ├── ChatRequest.java
    │       └── ChatResponse.java
    └── resources/
        ├── static/
        │   ├── index.html               # RDF upload page
        │   ├── books.html               # Books list + add/edit
        │   ├── book-details.html        # Book details page
        │   ├── graph.html               # RDF graph visualization
        │   └── js/app.js                # Frontend + chatbot widget
        └── xml/
            ├── books.rdf                # RDF/XML dataset
            ├── ontology.owl             # OWL ontology
            └── sparql_owl.txt           # 5 SPARQL queries
```