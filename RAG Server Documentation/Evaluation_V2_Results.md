# Evaluation v2 measured results

66 authored cases: 52 development, 14 published challenge (49 and 12 with expected evidence; 3 and 2 unavailable). V1 tests remain intact. These are task-specific preliminary judgements, not independent or participant evaluations.

Corpus SHA-256: 6242d53e211067bbd7ff0d7e84195becd8510bdd3c56a3a271502bb89d1a10b5

| Engine | Set | Hit @5 | Evidence recall @5 | Complete @5 | MRR |
| --- | --- | ---: | ---: | ---: | ---: |
| bm25 | development | 57.1% | 45.9% | 34.7% | 0.471 |
| bm25 | challenge | 50.0% | 50.0% | 50.0% | 0.373 |
| fielded_lexical | development | 65.3% | 55.1% | 44.9% | 0.546 |
| fielded_lexical | challenge | 75.0% | 66.7% | 58.3% | 0.579 |
| lexical_fusion | development | 69.4% | 57.1% | 44.9% | 0.555 |
| lexical_fusion | challenge | 50.0% | 50.0% | 50.0% | 0.453 |

## Development category results

| Engine | Category | Evidence cases | Hit @5 | Complete @5 |
| --- | --- | ---: | ---: | ---: |
| bm25 | authority | 1 | 100.0% | 100.0% |
| bm25 | identifier | 8 | 100.0% | 100.0% |
| bm25 | intention | 6 | 33.3% | 33.3% |
| bm25 | multi_evidence | 20 | 50.0% | 10.0% |
| bm25 | practical | 12 | 50.0% | 25.0% |
| bm25 | qualification | 2 | 50.0% | 50.0% |
| fielded_lexical | authority | 1 | 100.0% | 100.0% |
| fielded_lexical | identifier | 8 | 100.0% | 100.0% |
| fielded_lexical | intention | 6 | 33.3% | 33.3% |
| fielded_lexical | multi_evidence | 20 | 60.0% | 25.0% |
| fielded_lexical | practical | 12 | 66.7% | 41.7% |
| fielded_lexical | qualification | 2 | 50.0% | 50.0% |
| lexical_fusion | authority | 1 | 100.0% | 100.0% |
| lexical_fusion | identifier | 8 | 100.0% | 100.0% |
| lexical_fusion | intention | 6 | 50.0% | 50.0% |
| lexical_fusion | multi_evidence | 20 | 60.0% | 20.0% |
| lexical_fusion | practical | 12 | 75.0% | 41.7% |
| lexical_fusion | qualification | 2 | 50.0% | 50.0% |

## Failure diagnostics (development)

| Engine | No expected source | Source found, passage missing | Mandatory evidence missing |
| --- | ---: | ---: | ---: |
| bm25 | 10 | 11 | 11 |
| fielded_lexical | 9 | 8 | 10 |
| lexical_fusion | 8 | 7 | 12 |

No adapter made an explicit answer or abstention decision. Answer behaviour, real semantic retrieval, runtime permissions and comparable human outcomes were not evaluated. The public challenge set has only 12 evidence cases; do not generalise percentages. Full per-question ranks, missing groups, dataset hash and breakdowns are available using the documented JSON output command. Compact machine-readable summaries and failure IDs are saved as eval_v2_results.json.
