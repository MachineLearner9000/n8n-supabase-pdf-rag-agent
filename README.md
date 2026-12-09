# 📚 Company PDF & Policy RAG Assistant (n8n + Supabase pgvector)

A persistent Retrieval-Augmented Generation (RAG) knowledge assistant built with **n8n**, **Supabase (`pgvector`)**, **Google Gemini Embeddings**, **Groq LLM**, and **Telegram**. Companies can upload PDFs via a web form and allow staff or customers to query policies, manuals, and brochures accurately on Telegram without hallucinations.

## ✨ Key Features
- **No-Code Web Form Ingestion:** Built-in n8n Form Trigger accepts `.pdf` uploads, splits text into overlapping chunks, and stores 3072-dimensional embeddings permanently in Supabase.
- **Grounded Semantic Search:** Retrieves the most relevant document chunks via `match_documents` before generating answers.
- **Bilingual & Context-Aware:** Supports English and Romanized Nepali queries with per-user Telegram session memory.

## 🏗️ Architecture
- **Ingestion Pipeline:** `n8n Form Trigger (.pdf)` ➔ `Default Data Loader + Splitter` ➔ `Google Gemini Embeddings` ➔ `Supabase Vector Store (Insert)`
- **Retrieval Agent:** `Telegram Trigger` ➔ `AI Agent (Groq LLM + Simple Memory + Supabase Vector Tool)` ➔ `Telegram Reply`

## 🗄️ Supabase SQL Setup
Run this in your Supabase SQL Editor before importing the workflow:
\`\`\`sql
create extension if not exists vector;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(3072)
);

create function match_documents (
  query_embedding vector(3072),
  match_count int default null,
  filter jsonb default '{}'
) returns table (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
)
language plpgsql
as $$
#variable_conflict use_column
begin
  return query
  select id, content, metadata, 1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where metadata @> filter
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
\`\`\`

## 👤 Author
**Ankush Sedhai** — B.Tech in Artificial Intelligence, Kathmandu University ([@MachineLearner9000](https://github.com))
