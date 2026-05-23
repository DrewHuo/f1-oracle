# F1 Strategy Oracle

## Project goal
Build a GraphRAG system over Formula 1 historical data. Three layers:
1. Data ingestion (Ergast API, FastF1, Wikipedia) into Neo4j
2. Hybrid retrieval (GNN embeddings + graph traversal + text vector search)
3. LLM synthesis (Claude/GPT-4 generates answers from assembled context)

## Tech stack
- Python 3.11+
- Neo4j (graph database)
- PyTorch + PyTorch Geometric (GNN training)
- pgvector or Chroma (vector store)
- FastAPI (backend) + Streamlit (demo UI)
- uv for dependency management

## Code standards
- Type hints on all functions
- Black formatting, 100 char line length
- Docstrings on public functions