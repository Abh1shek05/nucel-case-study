# Asynchronous processing and reliability

## Why asynchronous processing?

Extracting a webpage, analyzing it with an LLM, and generating embeddings can take longer than a normal API request. The documented architecture therefore separates the save action from the processing work: the ingestion path stores a pending item, enqueues a background job, and returns without waiting for every AI step to finish.

## Processing stages

| Stage | Responsibility | Reliability behavior |
|---|---|---|
| Pending | Persist the new item and queue work | The user can complete the save action without waiting for AI processing |
| Extraction | Fetch and parse readable content from the source | If extraction is unavailable, the system can retain the available link/title or use permitted raw content rather than inventing content |
| Analysis | Generate summary, tags, category, sentiment, and key topics | AI-excluded content can bypass AI processing based on configured rules |
| Embedding | Generate a vector for semantic retrieval | Best-effort; an embedding failure need not block keyword search |
| Complete | Mark the item ready and trigger relevant notifications or automations | Completion is distinct from the initial save request |

## Retry and failure handling

The engineering notes describe retrying failed jobs with backoff. If retries are exhausted, the item is marked failed and the failure can be surfaced with a retry path. This keeps transient provider or extraction failures from becoming silent data loss.

## Cost and provider controls

My contribution summary includes work on multi-provider LLM routing, model fallbacks, usage monitoring, and cost controls. These controls are important because the cost profile of a content-processing pipeline depends on source length, extraction success, model choice, retry behavior, and whether a task actually needs an LLM call.

## Operational metrics worth tracking

- Time from save request to completed item.
- Extraction success rate by source type.
- Analysis and embedding failure rates.
- Retry count and terminal failure rate.
- Queue age and processing throughput.
- AI tokens and cost per processed item.
- Percentage of items that remain keyword-searchable after embedding failure.

Exact queue names, production hostnames, credentials, and infrastructure configuration are intentionally not included in this public document.
