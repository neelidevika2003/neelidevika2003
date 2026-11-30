# Neeli Devika

### Python backend & generative AI engineering

Bengaluru, India · [Portfolio](https://neelidevika2003.github.io/) · [Email](mailto:devi2026n@gmail.com)

I work on backend services, document retrieval and agent workflows. My experience includes FastAPI services, Azure OpenAI integrations, Azure AI Search, and product and order search with ADK.

## Selected work

### [Order Desk MCP](https://github.com/neelidevika2003/order-desk-mcp)

Typed product and order tools exposed over Model Context Protocol. The runnable client starts a real stdio session, discovers the tool schemas and reads timestamped shipment history.

**Python · FastMCP · SQLite**

### [Citation Search API](https://github.com/neelidevika2003/citation-search-api)

Paragraph retrieval with SQLite FTS5 and BM25 ranking. Each result includes a source reference and content fingerprint. Re-indexing replaces a document in one transaction so old passages disappear together.

**FastAPI · SQLite FTS5 · HTTP APIs**

### [Document Ingest Queue](https://github.com/neelidevika2003/document-ingest-queue)

Content hashes deduplicate incoming documents. Expiring worker leases recover interrupted jobs, while ownership checks prevent an obsolete worker from overwriting a newer result.

**Python · SQLite · Worker recovery**

### [RAG Release Check](https://github.com/neelidevika2003/rag-release-check)

Compares saved retrieval and citation outcomes per case. The included example catches a stale source even when the baseline and candidate have equal aggregate pass counts.

**Python · Evaluation · JSONL**

## Tools I work with

Python, SQL, FastAPI, Flask, PostgreSQL, MongoDB, Azure OpenAI, Azure AI Search, LangChain, ADK and FastMCP.

## Explore the code

Each project includes setup instructions, a runnable example, tests and a GitHub Actions workflow. The examples use sample data and run locally. Across the four projects, 18 tests passed during local verification.
