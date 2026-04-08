# Workload Model

## Assumptions

This model simulates a mid-sized **merchant payments or transaction operations SaaS platform** used by support, finance operations, or back-office teams.

## User Mix

- 15% authentication users
- 20% dashboard / account context users
- 30% search / inquiry users
- 20% batch / update users
- 15% export / reconciliation users

## Why This Mix

Back-office fintech systems are often:
- inquiry-heavy during normal operations
- write-sensitive during batch actions or exception handling
- vulnerable to slower export/reconciliation jobs during peak periods

## Ramp Strategy Example

### Baseline
- 50 users over 5 minutes
- 10 minutes hold

### Peak
- 150 users over 10 minutes
- 20 minutes hold

### Stress
- 150 to 500 users over 15 minutes

### Spike
- 30 to 200 users in less than 1 minute

### Soak
- 75 users for 4 to 8 hours

## Think Time

To keep the tests more realistic:
- 2 to 4 seconds between normal inquiry actions
- 3 to 6 seconds before write/update actions
- 5 to 8 seconds before export-style requests

## Suggested Interpretation

If login holds steady but search and export degrade first, the likely bottleneck is usually not auth. It may be read-heavy processing, payload size, or downstream query cost.

If write actions degrade earlier than reads, the likely issue is concurrency-sensitive update handling.
