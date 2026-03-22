# RAG Document Chatbot

This project is a simple Retrieval-Augmented Generation (RAG) chatbot built using LangChain.

## Features
- Ask questions from documents (PDF)
- Uses embeddings and vector database
- Retrieves relevant information based on query
- Generates accurate answers using LLM

## Tech Stack
- Python
- LangChain
- FAISS (Vector Database)
- OpenAI / LLM

## How it Works
1. Load PDF document
2. Split text into smaller chunks
3. Convert chunks into embeddings
4. Store embeddings in vector database
5. Retrieve relevant chunks based on user query
6. Generate answer using LLM

## Usage
- Open the notebook `L6-Chat.ipynb`
- Run all cells
- Ask questions based on the document

## Note
This project demonstrates the core concept of Retrieval-Augmented Generation (RAG) for building intelligent document-based chat systems.
