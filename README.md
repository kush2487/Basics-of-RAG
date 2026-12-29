# Learning RAG

A small command-line project for learning the basics of retrieval-augmented generation (RAG). It indexes Markdown documents, retrieves the most relevant text for a question, and sends that text to a local language model to produce an answer.

## How it works

1. The program reads each `.md` file in the `docs/` folder.
2. It splits the documents into chunks at blank lines and removes surrounding whitespace.
3. Ollama creates an embedding vector for every chunk.
4. When you ask a question, the program embeds it and compares it with the chunk vectors using cosine similarity.
5. It selects the three highest-scoring chunks and includes them as context in a prompt to the chat model.
6. The chat model answers using only the retrieved context. If the context does not contain the answer, the prompt asks it to say “I don't know.”

## Requirements

- Python 3.12 or newer
- [Ollama](https://ollama.com/) running locally at `http://localhost:11434`
- The `nomic-embed-text` embedding model
- The `qwen3:4b-instruct` chat model

Pull the models with Ollama if they are not already installed:

```bash
ollama pull nomic-embed-text
ollama pull qwen3:4b-instruct
```

Install the Python dependencies from this project using `uv`:

```bash
uv sync
```

## Run the project

Start Ollama, then run:

```bash
uv run python rag.py
```

Type a question at the `Ask:` prompt. The program prints the retrieved context followed by the generated answer. Use `Ctrl+C` to exit.

## Add documents

Place Markdown (`.md`) files in `docs/`. The program treats text separated by blank lines as individual chunks. The current sample document is [`docs/handbook.md`](docs/handbook.md).

## Project files

- `rag.py` — document loading, embeddings, similarity-based retrieval, and the question-answer loop.
- `docs/` — Markdown source documents that are indexed at startup.
- `main.py` — a small starter entry point; the RAG workflow currently runs from `rag.py`.
- `pyproject.toml` and `uv.lock` — project metadata, dependencies, and locked versions.
