# RAG Knowledge Base Pipeline (n8n + Qdrant Vector Database)

A from scratch Retrieval Augmented Generation (RAG) system built in n8n, using a real vector database (Qdrant) rather than relying on any platform's built in RAG feature.

## What it does

Lets an AI agent (voice or chat) answer questions accurately from a business's own documents, instead of guessing from general training knowledge or a hardcoded script.

Two flows in one workflow:

1. **Ingestion**: reads source documents, splits them into chunks, embeds each chunk, and stores them in a vector database
2. **Query**: takes an incoming question, finds the most relevant chunks via semantic search, and asks an LLM to answer using only that retrieved context

## The problem this solves

Hardcoded FAQ scripts break the moment a business updates its pricing, hours, or policies, since someone has to manually rewrite the agent's logic. RAG solves this by pointing the agent at the source document directly. Update the document, and the agent's answers update automatically, with no prompt engineering required for every change.

## Architecture

**Ingestion flow:**
```
Manual Trigger
      |
      v
Read Knowledge Base Files (.txt/.md)
      |
      v
Document Loader -> Text Splitter (1000 char chunks, 150 overlap)
      |
      v
OpenAI Embeddings (text-embedding-3-small)
      |
      v
Qdrant Vector Store (insert)
```

**Query flow:**
```
Webhook (question comes in from voice/chat agent)
      |
      v
OpenAI Embeddings (embed the question)
      |
      v
Qdrant Vector Store (retrieve top 4 relevant chunks)
      |
      v
Build context block from retrieved chunks
      |
      v
LLM (GPT-4o-mini), answer STRICTLY from context
      |
      v
Respond with answer
```

## Why chunking and top K retrieval matter

**Chunk size (1000 chars) with overlap (150 chars):** small enough that each chunk stays focused on one topic (so retrieval is precise), with overlap so a sentence isn't awkwardly cut in half between two chunks.

**Top K = 4:** retrieves multiple chunks rather than just the single closest match, since a good answer sometimes needs context from more than one section of a document.

## Tech stack

- **n8n** for orchestration of both the ingestion and query pipelines
- **Qdrant**, an open source vector database (self hostable or cloud)
- **OpenAI Embeddings API** (`text-embedding-3-small`), which converts text into vectors for semantic search
- **OpenAI Chat Completions API** (`gpt-4o-mini`), which generates the final answer from retrieved context

## Setup

1. Spin up a Qdrant instance (free cloud tier at qdrant.tech, or self host via Docker: `docker run -p 6333:6333 qdrant/qdrant`)
2. Import `Portfolio_RAG_VectorDB_Project.json` into n8n
3. Add credentials:
   - OpenAI API key (`httpHeaderAuth`)
   - Qdrant API credentials (URL and API key if using cloud)
4. Create a folder of sample `.txt` documents (e.g. a fictional business's FAQ/policies) and place them where the ingestion flow's file read node points
5. Run the **Manual Trigger** to ingest the documents into Qdrant
6. Test the **Query webhook** with a POST request: `{ "question": "What are your hours?" }`

## AI agent's role

This pipeline is designed to sit behind a conversational voice or chat agent, but the pipeline itself is agent agnostic. Any front end that can send a `{ "question": "..." }` POST request can use it. The AI does two distinct jobs here: the embedding model turns text into vectors for retrieval (both when ingesting documents and when handling a live question), and the chat model generates the final natural language answer, constrained to only use the retrieved context. Separating retrieval from generation is what makes this RAG rather than just "ask the model and hope it knows."

## Error handling and testing

- **Input validation**: the query webhook checks that a `question` field is actually present before doing any embedding or retrieval work, and returns a clear error if it's missing.
- **Retrieval failure handling**: if the Qdrant vector search call fails (service unreachable, collection not found, auth issue), an error branch catches it and returns a graceful spoken fallback ("I'm having trouble accessing our knowledge base right now") instead of the workflow failing silently.
- **Generation failure handling**: if the final LLM call fails after retrieval succeeded, a separate fallback responds with an apologetic message asking the caller to try again, rather than leaving the request hanging with no response at all.
- **Testing approach**: tested by ingesting a small sample knowledge base (the "Nexus Hub" style FAQ document), then querying it with both in scope questions (confirming the retrieved chunks and answer were accurate) and clearly out of scope questions (confirming the model says it doesn't have that information rather than hallucinating an answer), plus deliberately pointing the Qdrant node at a non existent collection to confirm the retrieval fallback triggers correctly.

## Note

Built as a generalized demo with a fictional knowledge base and placeholder credentials, not tied to any real business or client data. This is a genuine from scratch RAG build (own vector database, own chunking/retrieval logic), distinct from using a platform's built in RAG feature.
