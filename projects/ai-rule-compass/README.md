# AI Rule Compass

**Privacy-first regulatory intelligence and hybrid information retrieval for AI, data protection and cybersecurity sources.**

## Project overview

Rules, guidance, deadlines and news about AI, data protection and cybersecurity are spread across many websites and change over time. AI Rule Compass collects configured sources, stores document versions, detects changes and makes relevant passages searchable with source references.

## Role

**Project Lead — Product Requirements, Architecture Decisions and Evaluation**

Set product goals and requirements, made key design decisions, tested the system with real questions and directed development. This role description distinguishes product and technical direction from implementation work performed by other contributors.

## How it works

1. Collects 53 configured sources covering EU and German law, authorities and news. Respects robots.txt. For press sources, stores only the headline, teaser and link.
2. Extracts content from HTML, PDF and RSS, then detects changes using document fingerprints.
3. Segments legal texts into articles, paragraphs, recitals and annexes.
4. Uses hybrid retrieval: BM25 keyword search, bge-m3 embeddings and closeness ranking.
5. Provides a bilingual web interface, 40 prepared answers with sources and a weekly briefing.

## Key design decisions

- **Local-first:** queries stay private.
- **Evidence before generation:** search returns original passages or prepared answers; it does not ask an AI model to generate answers during search.
- **Source trust:** four source-trust levels, with warnings for weak matches.
- **Safe abstention:** reports "No source found" when evidence is insufficient.
- **Responsible collection:** respects robots.txt and limits press storage to headline, teaser and link.

A small local LLM was tested and rejected because it often selected the wrong sentence. This decision prioritised reliable source retrieval over adding generative AI for its own sake.

## Technology

Python 3.13, SQLite, FTS5, sqlite-vec, ONNX Runtime, bge-m3 (int8), lxml, trafilatura, pypdf, feedparser, Jinja2, pytest and Git.

## Evaluation results

- 347 documents collected.
- 11,362 passages indexed.
- 120 automated tests.
- 80 unseen AI-written evaluation questions.
- Correct source ranked first: **79%**.
- Correct source in the top five: **91%**.

These are retrieval evaluation results on the stated 80-question test set, not a claim of legal correctness or regulatory compliance.

## Skills demonstrated

Information retrieval, hybrid search, embeddings, document-processing pipelines, web data collection, evaluation design, privacy by design, source provenance, testing and product/architecture decision-making.

## Portfolio summary

AI Rule Compass is a privacy-first regulatory intelligence platform that collects, versions and searches official AI, data protection and cybersecurity sources using hybrid information retrieval.
