# Sample Summary Report

## Test: Peak Load - Mixed Workflow

- concurrent users: 150
- ramp-up: 10 minutes
- hold time: 20 minutes

## Example Findings

- login stayed within target until around 130 concurrent users
- authenticated dashboard reads were stable under moderate concurrency
- search latency began to rise first when heavier mixed traffic was introduced
- batch update requests showed more variable response times than read-only flows
- export-style requests were the slowest transactions and the clearest timeout-risk area

## Example Interpretation

This pattern is common in transaction-heavy SaaS systems:
- auth may remain healthy
- inquiry traffic degrades next as concurrency rises
- heavier export/reconciliation style requests become the main bottleneck
- write-heavy actions can show bursty latency under mixed load

## Example Recommendation

Prioritize analysis of:
1. search response timing under peak mixed traffic
2. heavier export/read operations
3. concurrency-sensitive update paths
