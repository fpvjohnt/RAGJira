# RAGJira

A Retrieval-Augmented Generation (RAG) system that analyzes Jira maintenance tickets and generates executive-level insights. RAGJira processes raw ticket data, builds a semantic search index, and uses natural language generation to answer analytical questions about incident patterns, root causes, and recommendations.

## How It Works

RAGJira follows a multi-stage pipeline:

1. **Inspect** raw Jira CSV data to validate structure and content
2. **Prepare** ticket text by combining summary, description, comments, and metadata into a unified field
3. **Clean** the text by removing markdown artifacts, boilerplate, URLs, and normalizing labels into natural language
4. **Index** the cleaned text into a FAISS vector store using sentence embeddings
5. **Query** the index with natural language questions, retrieve the most relevant tickets, and generate structured summaries using FLAN-T5

```
apt_tickets_complete_cleaned.csv
        │
        ├── step1_inspect_csv.py        → Validate CSV structure
        ├── step2_prepare_text.py        → Combine text fields → data/jira_cleaned.csv
        ├── step5_clean_descriptions.py  → Normalize text     → data/jira_cleaned_ready.csv
        ├── step3_build_index.py         → Build FAISS index  → data/jira_index.faiss
        │                                                      → data/jira_reference.csv
        └── step4_generate_insights.py   → Interactive Q&A    → data/generated_insights.csv
```

## Requirements

- Python 3.8+
- Dependencies listed in `requirements.txt`:
  - `transformers` — Hugging Face (FLAN-T5 for text generation)
  - `sentence-transformers` — Sentence embeddings (all-MiniLM-L6-v2)
  - `faiss-cpu` — Facebook AI Similarity Search for vector indexing
  - `datasets` — Hugging Face datasets utilities
  - `langchain` — LLM orchestration framework
  - `pandas` — Data manipulation and CSV I/O

## Setup

```bash
pip install -r requirements.txt
```

Place your Jira export as `apt_tickets_complete_cleaned.csv` in the project root. The CSV should contain columns: `Ticket Key`, `Summary`, `Description`, `Last Comment`, `Store Number`, `Status`, `Priority`, `Business Priority`, `Blocked Status`, and `Request Status`.

## Usage

Run the pipeline steps in order:

```bash
# 1. Inspect the raw CSV (optional — validates structure and checks for nulls)
python step1_inspect_csv.py

# 2. Combine text fields into a single column
python step2_prepare_text.py

# 3. Clean and normalize the text for better embedding quality
python step5_clean_descriptions.py

# 4. Build the FAISS vector index from cleaned text
python step3_build_index.py

# 5. Ask analytical questions and generate insights
python step4_generate_insights.py
```

Step 5 is interactive — it prompts you for a question, retrieves the 10 most relevant tickets via semantic search, and generates a structured executive summary with findings, root causes, and recommendations. Results are saved to `data/generated_insights.csv`.

## Project Structure

| File | Purpose |
|------|---------|
| `step1_inspect_csv.py` | Display columns, sample rows, null counts, and text length stats |
| `step2_prepare_text.py` | Concatenate Summary, Description, Last Comment, and metadata into one `text` field |
| `step5_clean_descriptions.py` | Remove markdown, URLs, boilerplate; convert labels to natural phrasing |
| `step5_rewrite_tickets.py` | Alternative text rewriting approach using string replacement |
| `step3_build_index.py` | Encode cleaned text with SentenceTransformer and build a FAISS L2 index |
| `step4_generate_insights.py` | Full RAG pipeline: query → retrieve → generate → save |
| `inspect_csv.py` | Standalone CSV inspection utility (similar to step1) |
| `rag_index.py` | Standalone indexing script for sample documents |
| `rag_query.py` | Standalone retrieval-only query demo |
| `rag_generate.py` | Standalone RAG generation demo with MTTR-focused prompts |

## Models Used

- **all-MiniLM-L6-v2** — Generates 384-dimensional sentence embeddings for semantic similarity search
- **google/flan-t5-base** — Generates analytical summaries from retrieved ticket context using beam search (num_beams=4)

## Output

Generated insights are appended to `data/generated_insights.csv` with columns:
- `timestamp` — When the query was run
- `query` — The analytical question asked
- `insight` — The generated executive summary