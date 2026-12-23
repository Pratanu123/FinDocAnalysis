# Financial Document Analysis Assistant

**Status: design only. There is no application code in this repository yet.**

A system design for an assistant that lets an investment analyst upload filings, investor decks and spreadsheets from several companies, then ask questions across all of them and check every number against its source.

**[Read the full design](financial_document_analysis_architecture.md)**

## The main idea

An LLM is good at reading messy documents and bad at being trusted with arithmetic. So the design splits the work:

| Task | Who does it |
|---|---|
| Parsing, units, currencies, periods | Code |
| Totals, growth rates, rankings | Code |
| Ambiguous labels and irregular tables | LLM, with output checked against a schema |
| Writing the answer | LLM, using approved evidence only |
| Checking that citations and numbers match | Code, before the answer is shown |

```mermaid
flowchart LR
    F[PDF, DOCX, XLSX, TXT] --> P[Parse and keep source locations]
    P --> S[(Facts in SQL + search index)]
    Q[Analyst question] --> E[Gather evidence]
    S --> E
    E --> C[Calculate in code]
    C --> A[LLM writes the answer]
    A --> G{Citations and numbers match?}
    G -->|yes| O[Answer with sources]
    G -->|no| X[Remove or qualify the claim]
```

## What the design covers

- Ingestion for four file formats, keeping page, sheet and cell references
- Data model for documents, financial facts, claims and citations
- Hybrid keyword and vector retrieval, with structured queries for figures
- Handling conflicting sources, missing periods and mismatched currencies
- Follow-up questions such as "what about their margins?"
