# Performance Test Scenarios

## Scenario 1: Login Load
Goal: validate concurrent operator login and token generation.

## Scenario 2: Dashboard / Session Context
Goal: measure authenticated read response times after login.

## Scenario 3: Inquiry / Search
Goal: measure concurrent transaction or merchant lookup behavior using varied search terms.

## Scenario 4: Batch / Queue Update
Goal: validate write-heavy request performance and stability under concurrency.

## Scenario 5: Export / Reconciliation Style Load
Goal: assess heavier response timing and timeout risk for report-like requests.

## Scenario 6: Mixed End-to-End Journey
Goal: simulate realistic payments operations activity across login, inquiry, update, and export-style workflows.
