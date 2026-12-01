# Architecture and product data flow

## Product context

Nucel brings saved social content, articles, newsletters, and other web resources into a personal library. It extracts readable content where available, enriches it with AI-generated metadata, and makes it available for keyword and semantic retrieval. Users can ask questions in natural language and receive answers grounded in their own saved items, with source references.

The public website describes three broad steps: save from a source, let Nucel read and organize the content, then ask questions about the resulting library. It also makes clear that inaccessible pages may be retained as links and titles without fabricating a summary.

## Product surfaces

The engineering documentation describes five applications:

- **Web application (`apps/web`)** — main product UI and API surface; also contains the worker source code.
- **Mobile application (`apps/mobile`)** — Expo / React Native client and mobile save entry point.
- **Browser extension (`apps/extension`)** — Manifest V3 extension for saving supported web content.
- **Landing website (`apps/landing`)** — public product and marketing experience.
- **Admin application (`apps/admin`)** — separate operator-facing application, not a regular user feature.

The applications share packages for AI, database access, shared schemas/types, and UI components. This case study intentionally omits private deployment identifiers and operational configuration.

## High-level architecture

```mermaid
flowchart TD
    WEB[Web app] --> INGEST[Ingestion API]
    MOB[Mobile app] --> INGEST
    EXT[Browser extension] --> INGEST
    INGEST --> ITEM[Persist pending item]
    ITEM --> QUEUE[Background queue]
    QUEUE --> EXTRACT[Extract / parse content]
    EXTRACT --> ANALYZE[LLM analysis]
    ANALYZE --> EMBED[Embedding generation]
    EMBED --> STORE[(PostgreSQL + pgvector)]
    STORE --> SEARCH[Keyword / semantic / hybrid search]
    SEARCH --> CONTEXT[Retrieve relevant saves]
    CONTEXT --> CHAT[Grounded answer + citations]
```

## Save-to-knowledge lifecycle

The documented ingestion pattern separates request handling from processing:

1. An ingestion surface submits a link or supported content.
2. The application stores a pending item.
3. A background job is queued for processing.
4. A worker extracts and parses the content behind the link.
5. AI workflows generate a summary, tags, category, sentiment, and key topics where supported.
6. An embedding is generated for semantic retrieval.
7. The completed item becomes available to search and chat.

Embedding generation is documented as best-effort: if embedding generation fails, an item can still remain available to keyword search. The processing lifecycle and retry behavior are described in [Asynchronous processing](async-processing.md).

## Search and answer flow

Search can use PostgreSQL full-text search, vector similarity through pgvector, or a hybrid approach. Chat retrieves relevant saved items, builds context from those results, and generates an answer with source IDs that can be used to present citations. The intended product behavior is that users can inspect the source saves behind an answer rather than treating the generated response as an unsupported assertion.

## Optional learning layers

The engineering documentation describes an optional learning system layered on top of the core save/search/chat experience. The layers include an interest model, interaction events, long-term memory notes, a learned re-ranker, topic clusters, and topic-gap detection. These are separately gated; the base product does not depend on all learning features being enabled.

See [Personalization](personalization.md).
