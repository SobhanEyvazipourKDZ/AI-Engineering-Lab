# AI Engineering Lab

A collection of practical Python implementations covering AI Engineering concepts, including LLM applications, Prompt Engineering, Embeddings, RAG, AI Agents, and Multi-Agent Systems.

## Requirements

- Python 3.12
- Pipenv
- A Groq API key. Some scripts also require a Hugging Face token, a Tavily API key, or a PostgreSQL database.

## Setup

Install the dependencies and activate the virtual environment:

```bash
pipenv install
pipenv shell
```

Create a `.env` file in the project root:

```env
GROQ_API_KEY=<your groq key>
HF_TOKEN=<your hugging face token>
TAVILY_API_KEY=<your tavily key>
DATABASE_URL=<postgres connection uri>
```

Environment variables are automatically loaded using `python-dotenv`.

## Running

Run individual scripts using Pipenv:

```bash
pipenv run python rag.py
```

Scripts with an interactive chat interface read user input from the terminal. Type `q` to exit.

## Scripts

| File | Description |
|---|---|
| `chat_bot.py` | Streaming chatbot using the Groq API. Manages conversation history, summarizes previous messages, counts tokens, enforces prompt-length and daily token limits, and estimates API costs. |
| `sentiment_analysis.py` | Zero-shot sentiment classification using a pretrained Hugging Face Transformers model. |
| `embedding.py` | Generates sentence embeddings using Sentence Transformers and implements cosine similarity and semantic search. |
| `rag.py` | Implements a Retrieval-Augmented Generation pipeline for document-based question answering using text splitting, embeddings, ChromaDB, and source-grounded responses. |
| `agent.py` | Builds a LangChain agent with external tools, including web search and weather retrieval, while maintaining conversation history. |
| `checkpointers.py` | Demonstrates persistent conversation state management using LangGraph, PostgreSQL checkpointers, and conversation summarization. |
| `graph.py` | Implements a LangGraph writing and reviewing workflow with iterative refinement based on evaluation scores and feedback. |
| `multi_agent.py` | Demonstrates the Supervisor multi-agent architecture, where a central agent delegates tasks to specialized agents. |
| `prompt_template.py` | Demonstrates structured prompt design and structured output generation using Pydantic and JSON Schema. |
| `pydantic_validation.py` | Explores Pydantic models, data validation, and structured data handling. |

## Notes

- `rag.py` uses content-based document identifiers to prevent duplicate document ingestion when rebuilding the vector store.
- `chat_bot.py` demonstrates token-aware conversation management and automatic history summarization.
- `checkpointers.py` uses PostgreSQL to persist agent states across sessions.
- `.env` and generated vector database files are excluded from version control.

## Author

**Sobhan Eyvazipour**

GitHub: [SobhanEyvazipourKDZ](https://github.com/SobhanEyvazipourKDZ)
