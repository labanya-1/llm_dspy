# llm_dspy

Unstructured Data Structuring with DSPy & LLMs
Overview

This project implements an end-to-end pipeline to convert unstructured web content into structured entities, relationships, and knowledge graphs using DSPy and Large Language Models (LLMs).

The system enforces structured outputs, handles LLM uncertainty using confidence-based loops, and prevents hallucinated results through strict validation.

Key Features

Schema-enforced entity extraction using DSPy and Pydantic

Confidence-based deduplication to resolve semantic duplicates

Relation extraction with controlled entity usage

Mermaid knowledge graph generation

Structured CSV output with noise filtering

Outputs

tags.csv – Deduplicated entities with semantic types per URL

mermaid_1.md – mermaid_10.md – Knowledge graphs for each source

File Structure
.
├── Unstructured_Data_DSPy.ipynb
├── tags.csv
├── mermaid_1.md
├── mermaid_2.md
├── mermaid_3.md
├── mermaid_4.md
├── mermaid_5.md
├── mermaid_6.md
├── mermaid_7.md
├── mermaid_8.md
├── mermaid_9.md
├── mermaid_10.md
└── README.md

How to Run

Open the Colab notebook

Add your LLM API key

Run all cells top-to-bottom

Generated files will be saved automatically

Technologies Used

Python · DSPy · Pydantic · BeautifulSoup · Mermaid · LLM API

Author

Labanya Roy
