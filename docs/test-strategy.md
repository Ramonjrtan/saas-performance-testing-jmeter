# Test Strategy

## Objective

To evaluate the performance, stability, and scalability of a **merchant payments operations portal simulation** using Apache JMeter and a public demo API target.

## Approach

The strategy focuses on realistic business workflows instead of isolated endpoint-only tests.

The suite is designed to mimic common back-office fintech / payments platform activity:
1. operator login
2. dashboard retrieval
3. inquiry / search activity
4. write-heavy queue or batch updates
5. reconciliation or export-style traffic
6. mixed workflow behavior

## Why this design is stronger

Many entry-level JMeter repositories only show:
- one endpoint
- no token handling
- no request chaining
- no business context

This repo intentionally includes:
- token extraction from login
- authenticated follow-up calls
- CSV-driven test data
- realistic business naming
- a mix of read-heavy and write-heavy flows
- stronger documentation for risk discussion

## Priority Risk Areas

1. authentication and session handling
2. inquiry/search response times
3. write-heavy queue or batch updates
4. heavier report/export-style reads
5. mixed workload stability
6. latency growth under concurrency

## Test Types

- baseline load
- peak load
- stress
- spike
- soak / endurance
- scalability progression

## Entry Criteria

- JMeter scripts validated
- public endpoints reachable
- test data prepared
- expected success criteria documented

## Exit Criteria

- target load completed
- result files generated
- p95 latency reviewed
- error trends assessed
- likely bottlenecks summarized

## Risks Considered

- token/login bottlenecks
- slow authenticated reads
- write latency spikes
- delay sensitivity on heavier responses
- performance degradation under mixed flows
- error bursts at higher concurrency
