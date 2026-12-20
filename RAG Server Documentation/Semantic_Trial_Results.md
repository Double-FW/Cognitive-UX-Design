# Semantic retrieval trial results — Cognitive-UX-Design

Run: 20 December 2026. Local CPU inference using pinned pretrained model files, not simulated embeddings. [Trial protocol](Semantic_Trial.md) · [Machine-readable results](semantic_trial_results.json).

Corpus and question hashes match the checked-in lexical baseline. No questions, evidence labels, chunks, regression floors or source selection were modified.

## Development

| Engine | Hit@5 | Evidence recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| BM25 | 57.1% | 45.9% | 34.7% | 0.471 | 5.3% |
| Fielded lexical | 65.3% | 55.1% | 44.9% | 0.546 | 10.5% |
| Lexical fusion | 69.4% | 57.1% | 44.9% | 0.555 | 10.5% |
| MiniLM | 67.3% | 59.2% | 51.0% | 0.476 | 21.1% |
| MiniLM + BM25 | 75.5% | 62.2% | 49.0% | 0.618 | 21.1% |
| BGE | 79.6% | 67.3% | 55.1% | 0.644 | 26.3% |
| BGE + BM25 | 73.5% | 58.2% | 42.9% | 0.618 | 10.5% |

49 evidence-bearing questions; 19 paired question families. 3 unavailable cases excluded from retrieval metrics.

Best lexical (Fielded lexical, Lexical fusion): 44.9% complete; best experimental (BGE): 55.1% complete. Difference: +10.2 percentage points. This is descriptive, not a significance test or model selection.

## Challenge

| Engine | Hit@5 | Evidence recall@5 | Complete@5 | MRR@10 | Paired complete@5 |
| --- | ---: | ---: | ---: | ---: | ---: |
| BM25 | 50.0% | 50.0% | 50.0% | 0.373 | 40.0% |
| Fielded lexical | 75.0% | 66.7% | 58.3% | 0.579 | 40.0% |
| Lexical fusion | 50.0% | 50.0% | 50.0% | 0.453 | 40.0% |
| MiniLM | 83.3% | 62.5% | 41.7% | 0.557 | 20.0% |
| MiniLM + BM25 | 83.3% | 75.0% | 66.7% | 0.596 | 60.0% |
| BGE | 91.7% | 79.2% | 66.7% | 0.582 | 40.0% |
| BGE + BM25 | 75.0% | 70.8% | 66.7% | 0.688 | 60.0% |

12 evidence-bearing questions; 5 paired question families. 2 unavailable cases excluded from retrieval metrics.

Best lexical (Fielded lexical): 58.3% complete; best experimental (MiniLM + BM25, BGE, BGE + BM25): 66.7% complete. Difference: +8.3 percentage points. This is descriptive, not a significance test or model selection.

## Decision

Retain lexical regression gates and review-only status. Compare failure IDs and independently review missing/alternative evidence before tuning. Challenge results are small and public; do not select a production system from these scores. No answer generation or abstention was evaluated.
