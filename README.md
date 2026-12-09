# 🦉 OwlBot — AI-Powered Conversational Knowledge Assistant

OwlBot is a full-stack conversational AI application that uses **Retrieval-Augmented Generation (RAG)** to provide context-aware, knowledge-grounded responses.

Built with React, TypeScript, LangChain, OpenAI, and Supabase, OwlBot retrieves relevant information from an external document knowledge base using semantic search before generating responses through a Large Language Model (LLM).

Instead of relying entirely on pretrained model knowledge, OwlBot combines LLM capabilities with external knowledge retrieval to produce more relevant and contextually informed answers.

## ✨ Key Features

- **Retrieval-Augmented Generation (RAG):** Enhances LLM responses with relevant information retrieved from an external knowledge base.
- **Semantic Search:** Uses OpenAI embeddings and vector similarity search to identify relevant document content based on query meaning.
- **Conversational Question Reformulation:** Converts context-dependent follow-up questions into standalone questions before retrieval.
- **Context-Grounded Responses:** Supplies retrieved document context alongside the original question to the LLM for answer generation.
- **Fallback Handling:** Includes prompt instructions for situations where the required information is unavailable in the retrieved context.
- **Modular Architecture:** Separates frontend interaction, question reformulation, document retrieval, context assembly, and response generation.
- **Authentication Interface:** Includes dedicated sign-in and sign-up interfaces.

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| LLM | OpenAI Chat Models |
| LLM Integration | LangChain – ChatOpenAI |
| Embeddings | OpenAI Embeddings |
| Vector Database | Supabase |
| Vector Retrieval | LangChain SupabaseVectorStore |
| Pipeline Orchestration | LangChain Runnables |
| Output Parsing | StringOutputParser |

## 🏗️ System Architecture

OwlBot follows a modular RAG architecture consisting of multiple processing stages.

### High-Level Workflow

```mermaid
flowchart TD
    A[User submits a question] --> B[Question Reformulation]
    B --> C[Standalone Question]
    C --> D[Semantic Retrieval]
    D --> E[Supabase Vector Store]
    E --> F[Retrieve Relevant Documents]
    F --> G[Context Assembly]
    G --> H[Answer Generation]
    A --> I[Original User Question]
    H --> J[OpenAI Chat Model]
    I --> J
    J --> K[String Output Parser]
    K --> L[Context-Grounded Response]
    L --> M[Chatbot Interface]
```

## ⚙️ How It Works

### 1. LLM and Vector Store Initialization

- Integrates OpenAI chat models and embedding models through LangChain.
- Establishes a Supabase client connection to access the document knowledge base.
- Configures `SupabaseVectorStore` using the documents table and `match_documents` retrieval function.
- Initializes a retriever abstraction using `vectorStore.asRetriever()`.

### 2. Conversational Question Reformulation

A dedicated question-generation chain uses LangChain's `PromptTemplate` and `ChatOpenAI`.

Its purpose is to transform conversational follow-up questions into standalone questions before retrieval.

For example:

- Previous context: "Explain how RAG works."
- Follow-up: "What are its advantages?"
- Reformulated query: "What are the advantages of Retrieval-Augmented Generation?"

This helps improve retrieval relevance when a question depends on earlier conversational context.

### 3. Semantic Document Retrieval

- Converts the reformulated question into an embedding representation using OpenAI Embeddings.
- Uses `SupabaseVectorStore` to perform semantic similarity search.
- Retrieves relevant document content from the external knowledge base.

### 4. Document Context Assembly

- Extracts the `pageContent` field from retrieved documents.
- Combines multiple document contents into a unified context string.
- Uses the assembled context as input for the answer-generation stage.

### 5. Context-Grounded Answer Generation

The answer-generation chain receives:

- Retrieved document context.
- Original user question.

The OpenAI chat model generates a response using the supplied context.

The prompt also includes fallback instructions for situations where the retrieved information does not contain the answer.

Finally, `StringOutputParser` extracts the generated response as plain text for the frontend.

## 🔗 LangChain Pipeline Orchestration

OwlBot uses LangChain's composable Runnable architecture to connect individual processing components.

Key components:

- **PromptTemplate:** Defines structured prompts for question reformulation and answer generation.
- **RunnableSequence:** Connects multiple processing stages into a unified execution pipeline.
- **RunnablePassthrough:** Preserves the original user input while independently processing the reformulated question.
- **StringOutputParser:** Converts model outputs into strings for subsequent application processing.

This separation makes individual stages easier to understand, maintain, and modify.

## 📁 Application Structure

The application follows a component-based frontend architecture with separate modules for chatbot functionality, authentication, API utilities, and LangChain processing.

The project includes:

- Reusable UI components.
- Chatbot interface components.
- Sign-in and sign-up interfaces.
- API utility modules.
- LangChain-related functionality.

## 🚀 Getting Started

### Prerequisites

- Node.js and npm
- OpenAI API key
- Supabase project with the required vector database configuration

### Installation

1. Clone the repository:

```bash
git clone https://github.com/AstikSharma/my-chatbot-app.git
cd my-chatbot-app
```

2. Install dependencies:

```bash
npm install
```

3. Configure the required environment variables for OpenAI and Supabase.

4. Start the development server:

```bash
npm run dev
```

5. Open the local URL provided by Vite in your browser.

*Note: Configure the environment variable names and Supabase database schema according to the actual project implementation. Keep API keys and credentials out of version control.*

## 🧠 Key Engineering Concepts

OwlBot demonstrates practical implementation of:

- Retrieval-Augmented Generation (RAG).
- Large Language Model integration.
- Text embeddings and vector representations.
- Semantic similarity search.
- Vector database integration.
- Conversational query reformulation.
- Context-grounded answer generation.
- Prompt engineering.
- Multi-stage LLM orchestration.
- Composable processing pipelines using LangChain Runnables.
- Modular frontend development with React and TypeScript.

## 🔮 Future Improvements

Potential areas for extending the current implementation:

- Implement a complete document ingestion and processing pipeline.
- Add document parsing, chunking, and embedding-generation workflows.
- Introduce persistent conversation history.
- Add source attribution and document references to generated answers.
- Implement configurable retrieval parameters and relevance thresholds.
- Evaluate retrieval quality and answer relevance using dedicated evaluation datasets.
- Add monitoring for retrieval latency and LLM response performance.

## 📌 Project Scope

The current implementation establishes the core RAG question-answering pipeline, including question reformulation, semantic retrieval, context assembly, and LLM-based response generation.

Document ingestion, parsing, chunking, and embedding-generation workflows are not currently documented as part of the implementation. Retrieval accuracy, response latency, and production-scale performance have also not been independently benchmarked.

---

**OwlBot — Bridging Large Language Models with External Knowledge through Retrieval-Augmented Generation.**
