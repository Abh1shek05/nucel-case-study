# Evaluation and reported metrics

This page separates the project figures provided in my resume notes from the evaluation evidence that should accompany them. The figures below are not independently audited in this case-study repository.

## Reported figures

| Metric | Reported value | What it refers to | Evidence to retain |
|---|---:|---|---|
| Workflow test volume | **5,000+ items** | Test items used across LLM workflows and retrieval work | Dataset description, item counts, test run date, inclusion criteria |
| RAG response time | **3-second median** | Reported median response time for the RAG experience | Sample size, time window, p50/p95, whether retrieval and generation are both included |
| Cost per item | **35% reduction** | Reported reduction after routing, fallbacks, usage monitoring, and cost controls | Before/after period, provider/model mix, token usage, extraction mix, retries, and cost formula |

## Make the measurements reproducible

### Workflow test volume

Document whether 5,000+ refers to unique source items, repeated test cases, or a combination. Record the supported source mix and how unreadable, duplicate, or unsupported URLs are handled.

### RAG latency

Define the measurement boundary. A useful report includes:

- p50 and p95 end-to-end response latency.
- Retrieval latency and model-generation latency separately.
- Dataset size and query count.
- Model/provider configuration and date of measurement.
- Whether results are warm-cache or cold-cache.

### Cost per item

Use a consistent formula and comparable workloads. Include provider/model rates, input/output tokens, embedding cost, retries, and any excluded processing. Compare the same source mix and quality threshold before and after the change.

## Retrieval quality

Latency and cost alone do not establish retrieval quality. Consider evaluating:

- Recall@K and Precision@K for retrieved saves.
- MRR or nDCG for ranking quality.
- Citation precision: whether each cited source supports the associated claim.
- Answer faithfulness against retrieved context.
- No-answer behavior when the library lacks supporting material.

## Publishing standard

Until raw evaluation artifacts are available, label these values as **reported project metrics**. Do not present them as independently validated benchmarks or imply that they apply to every user, query, source type, or production condition.
