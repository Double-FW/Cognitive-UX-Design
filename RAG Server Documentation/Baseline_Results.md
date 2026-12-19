# Offline keyword baseline

Python 3.12; reference BM25. Public challenge set is not a secret holdout. No-answer and answer behaviours are not scored.

## eval_questions.json

    OK: 26 questions valid (25 scored, 1 no-answer) against 252 chunks.
    group       n  src@1 chunk@1 evrec@1  src@3 chunk@3 evrec@3  src@5 chunk@5 evrec@5  src@10 chunk@10 evrec@10  MRR
    ALL        25   0.36    0.32    0.32   0.64    0.56    0.56   0.72    0.60    0.60   0.88    0.72    0.72  0.45
    fact       10   0.20    0.20    0.20   0.50    0.40    0.40   0.70    0.50    0.50   0.90    0.60    0.60  0.32
    qualifica   3   0.33    0.33    0.33   0.33    0.33    0.33   0.33    0.33    0.33   0.67    0.67    0.67  0.38
    routing    12   0.50    0.42    0.42   0.83    0.75    0.75   0.83    0.75    0.75   0.92    0.83    0.83  0.57
    text-only  25   0.36    0.32    0.32   0.64    0.56    0.56   0.72    0.60    0.60   0.88    0.72    0.72  0.45
    

## eval_holdback.json

    OK: 4 questions valid (3 scored, 1 no-answer) against 252 chunks.
    group       n  src@1 chunk@1 evrec@1  src@3 chunk@3 evrec@3  src@5 chunk@5 evrec@5  src@10 chunk@10 evrec@10  MRR
    ALL         3   0.67    0.00    0.00   0.67    0.33    0.33   0.67    0.33    0.33   1.00    0.33    0.33  0.17
    evidence_   1   0.00    0.00    0.00   0.00    0.00    0.00   0.00    0.00    0.00   1.00    0.00    0.00  0.00
    routing     1   1.00    0.00    0.00   1.00    0.00    0.00   1.00    0.00    0.00   1.00    0.00    0.00  0.00
    status      1   1.00    0.00    0.00   1.00    1.00    1.00   1.00    1.00    1.00   1.00    1.00    1.00  0.50
    text-only   3   0.67    0.00    0.00   0.67    0.33    0.33   0.67    0.33    0.33   1.00    0.33    0.33  0.17
    

Development top-five hit floor: 15/25. No tuning on challenge set.
