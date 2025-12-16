# llm_dspy


Unstructured Data Structuring with DSPy & LLMs
Overview

This project demonstrates an end-to-end pipeline for converting unstructured web content into structured, queryable knowledge using Large Language Models (LLMs) and DSPy.

The system treats LLMs as probabilistic components and applies schema validation, confidence-based correction loops, and strict output filtering to ensure reliable results.

Problem Statement

Unstructured data (articles, research papers, web pages) represents the majority of real-world data but cannot be directly analyzed or queried.
This project shows how LLMs can act as structured data compilers, transforming raw text into:

Typed entities

Deduplicated concepts

Explicit semantic relationships

Visual knowledge graphs

Pipeline Architecture
URL
 ↓
HTML Text Extraction
 ↓
Boilerplate Removal & Truncation
 ↓
Entity Extraction (DSPy + Pydantic)
 ↓
Confidence-Based Deduplication Loop
 ↓
Relation Extraction
 ↓
Mermaid Knowledge Graph
 ↓
Structured CSV Output

Key Features
Schema-Enforced Entity Extraction

Entity extraction is implemented using DSPy signatures backed by Pydantic models, forcing the LLM to produce structured outputs instead of free text.

Confidence-Based Deduplication

Semantic duplicates (e.g., abbreviations, plural forms) are resolved using a recursive LLM loop that continues until the model reports ≥90% confidence that all remaining entities are distinct.

Hallucination Prevention

Only entities from the deduplicated entity list are allowed as nodes in Mermaid diagrams, preventing hallucinated or invalid graph nodes.

Noise & Boilerplate Filtering

Web-specific artifacts such as URLs, crawler metadata (e.g., user-agent, robots policy), and navigation text are filtered out before final CSV generation.

Outputs
📄 Structured CSV (tags.csv)

Contains deduplicated semantic entities per source URL.

Column	Description
link	Source URL
tag	Exact entity string
tag_type	Semantic category
🧠 Knowledge Graphs (mermaid_1.md – mermaid_10.md)

Each input document produces a Mermaid flowchart visualizing extracted relationships.

All graphs:

Use valid Mermaid syntax

Contain only verified entities

Trim edge labels to ≤40 characters

Data Sources

The pipeline was applied to 10 heterogeneous sources, including:

Wikipedia

Nature

FAO

NCBI

ScienceDirect

Medscape

The Guardian

This validates robustness across scientific, medical, and general web content.

How to Run

Open the provided Colab notebook

Add your LLM API key

Run all cells top-to-bottom

Generated files:

tags.csv

mermaid_1.md … mermaid_10.md

Technologies Used

Python

DSPy

Pydantic

BeautifulSoup

Mermaid

OpenAI-compatible LLM API (LongCat)

Conclusion

This project demonstrates a production-ready approach to structuring unstructured data by combining:

Schema validation

Confidence-based correction loops

Strict output control

The result is a reliable and extensible pipeline suitable for real-world data engineering and LLM applications.
