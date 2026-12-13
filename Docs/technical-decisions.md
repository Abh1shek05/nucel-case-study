# Technical decisions and trade-offs

This page summarizes architectural choices visible in the project documentation. It is a case-study explanation, not a complete internal decision log.

## 1. Separate ingestion from AI processing

**Decision:** save requests enqueue background processing rather than waiting for extraction, analysis, and embedding to complete inline.

**Why it helps:** keeps the user-facing save action responsive and gives the processing pipeline room for retries, observability, and provider-specific handling.

**Trade-off:** introduces queue operations, worker lifecycle management, and eventual consistency between saving an item and its AI enrichment becoming available.

## 2. Combine full-text and vector retrieval

**Decision:** use PostgreSQL full-text search alongside pgvector embeddings.

**Why it helps:** exact terms and semantic similarity solve different retrieval problems. A user may remember the concept but not the title, or may need an exact phrase.

**Trade-off:** hybrid retrieval requires ranking logic and evaluation; a vector index alone does not guarantee useful results.

## 3. Centralize AI provider integration

**Decision:** route model calls through a shared AI package with centralized prompts and provider selection/fallback behavior.

**Why it helps:** creates a consistent place to manage model roles, prompts, usage, and fallback behavior across product surfaces.

**Trade-off:** routing policy becomes a shared dependency and must be monitored as providers change model availability, latency, and pricing.

## 4. Make advanced personalization optional

**Decision:** keep interest modeling, memory synthesis, learned re-ranking, clustering, and gap detection independently gated above the core save/search/chat experience.

**Why it helps:** the base product remains usable when experimental learning components are disabled, and advanced capabilities can be rolled out incrementally.

**Trade-off:** feature gates and multiple operating modes increase test coverage requirements.

## 5. Preserve source traceability

**Decision:** keep source references associated with retrieved context and generated answers.

**Why it helps:** users can inspect the original saved material behind an answer, improving transparency and making it easier to catch unsupported output.

**Trade-off:** citation quality depends on retrieval quality, source extraction, and correct mapping from generated claims to source items.

## Discussion topics for interviews

- How should lexical and semantic scores be normalized and blended?
- What is the right fallback when extraction succeeds but embedding generation fails?
- How should model routing balance cost, latency, and answer quality?
- How can long-term memory remain compact without losing source provenance?
- How should personalized re-ranking be evaluated against a non-personalized baseline?
