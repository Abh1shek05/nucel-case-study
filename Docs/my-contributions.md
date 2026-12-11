# My role and engineering contributions

## Role

**Technical Co-Founder · Nucel**  
**June 2026 – Present**

Nucel is an AI-powered personal knowledge management product. I co-build the platform and contribute to the engineering work that turns saved social content, articles, and digital resources into a searchable, personalized knowledge base.

## Contribution areas

### 1. AI/LLM workflow engineering

- Designed and developed LLM workflows for content summarization, tagging, and topic classification.
- Worked on embedding generation and semantic retrieval so saved resources can be found by meaning as well as exact wording.
- Exercised the workflows across **5,000+ test items** (project figure supplied in my resume notes).

### 2. Retrieval-augmented generation

- Contributed to the RAG architecture connecting vector search and contextual retrieval.
- Worked on grounding generated answers in a user's saved content and returning source citations.
- The project notes report a **3-second median response time** for the RAG experience; see [Evaluation and metrics](evaluation-and-metrics.md) for the measurement caveat.

### 3. Personalization and learning

- Contributed to user-interest modeling and interaction-based learning signals.
- Worked on long-term memory synthesis and topic clustering.
- Contributed to ML-based search re-ranking to improve the relevance of retrieved saves.

### 4. Backend and AI platform engineering

- Worked on asynchronous job processing for content ingestion and AI enrichment.
- Contributed to multi-provider LLM routing and model fallback behavior.
- Worked on usage monitoring and cost controls; project notes report a **35% reduction in cost per item**.

### 5. Product and co-founder responsibilities

- Co-build the product direction and technical implementation with the team.
- Work across product surfaces and shared platform capabilities rather than treating AI as an isolated feature.
- Help connect user-facing workflows — saving, organizing, searching, and asking — to the underlying data and AI systems.

## Role-to-system map

| My stated area of work | Related system area | Case-study detail |
|---|---|---|
| LLM workflows | Content analysis pipeline | [AI and retrieval](ai-and-retrieval.md) |
| Embeddings and semantic retrieval | Search/indexing | [AI and retrieval](ai-and-retrieval.md) |
| RAG and source-cited answers | Retrieval + chat | [Architecture](architecture.md) |
| Interest model and interaction learning | Personalization | [Personalization](personalization.md) |
| Memory synthesis and topic clustering | Learning system | [Personalization](personalization.md) |
| Asynchronous jobs and provider routing | Processing platform | [Asynchronous processing](async-processing.md) |
| Usage monitoring and cost controls | Evaluation / operations | [Evaluation and metrics](evaluation-and-metrics.md) |

## How to describe this accurately in interviews

Nucel is a collaborative co-founder project. I describe the work using verbs that reflect the actual level of ownership: **designed and developed** for workflows I directly built; **contributed to** or **worked on** for shared systems; and **co-built** for the overall product. I avoid implying that I independently implemented every subsystem.

For each contribution, be ready to explain:

1. The problem and user need.
2. The part of the architecture involved.
3. What I personally designed, coded, tested, or measured.
4. The alternatives and trade-offs considered.
5. The evidence used to evaluate the outcome.

## Metrics

The figures **5,000+ test items**, **3-second median RAG response**, and **35% lower cost per item** are supplied in my resume notes. They should be backed by test records, latency definitions, and before/after cost calculations before being presented as independently verified results.
