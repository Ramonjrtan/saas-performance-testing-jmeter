# FinTech / Payments SaaS Performance Testing QA Portfolio (JMeter)

## Overview

This portfolio project demonstrates how I would approach **performance testing for a transaction-heavy SaaS platform** using **Apache JMeter**, with a stronger **fintech / payments operations** angle to better match my background.

Instead of a generic “send the same request many times” demo, this repository is structured around **business-critical workflows** that are common in payment, merchant operations, CRM, and back-office SaaS platforms:

- operator login and session handling
- account / dashboard retrieval
- transaction or merchant search
- payment batch / cart-style workload updates
- export-style reporting under load
- mixed end-to-end workflow execution

It is built to show a **senior QA mindset**:
- realistic workload design
- parameterized test data
- token correlation
- business-flow-based scripting
- bottleneck analysis
- recruiter-friendly documentation

---

## Why I updated this version

The first version used placeholder domains and generic SaaS wording.

This version is stronger because it now:
- uses a **real public demo API target** for runnable JMeter examples
- maps those endpoints into a **fintech / payments operations portal simulation**
- explains exactly what each endpoint is standing in for
- makes the repository look more practical and more credible for recruiters

---

## Public API used in this repo

For safe, shareable, runnable examples, this portfolio uses **DummyJSON** as the public demo API target. DummyJSON provides public endpoints for login, users, search, carts, and mock data useful for testing and prototyping. The auth docs show login via `/auth/login`, token-based access to `/auth/me`, and support using credentials from the users dataset. Its docs also cover searchable resources and cart operations that are useful for building performance test examples. citeturn0search1turn2view0turn1view2

> Important:
> DummyJSON is **not** a real payment platform.
> In this repo, I use it honestly as a **public API test target** while framing the test design as a **payment operations SaaS simulation**.

---

## Simulated Business Context

This repository models a fictional **Merchant Payments Operations Portal** used by internal operations or support teams.

The simulated business flows include:
- analyst login
- dashboard / session context retrieval
- transaction or merchant lookup
- batch / queue style work item updates
- export-style reconciliation reporting
- mixed workflow activity under concurrent load

This makes the project relevant to:
- fintech and payments QA roles
- SaaS operations platforms
- back-office support systems
- CRM and case management platforms
- transaction-heavy enterprise applications

---

## Public API to FinTech Mapping

Because the public demo API is generic, this repo documents the mapping clearly.

| FinTech / Payments Portal Flow | DummyJSON Endpoint Used | Why it is useful in the demo |
|---|---|---|
| Operator login | `POST /auth/login` | realistic auth, token extraction, session handling |
| Dashboard / user context | `GET /auth/me` | validates authenticated reads using bearer token |
| Transaction / merchant search | `GET /products/search?q=...` | supports searchable dataset and response-time analysis |
| Batch / work item update | `PUT /carts/{id}` | useful stand-in for write-heavy queue or batch updates |
| Export / reconciliation-style load | `GET /products?limit=100&delay=1500` | useful surrogate for heavy report/export style reads |
| Mixed E2E flow | combined sequence | demonstrates realistic end-to-end workload behavior |

---

## What This Repository Demonstrates

This repository is designed to show:

- end-to-end performance testing mindset for transaction-heavy SaaS systems
- JMeter test planning and workload modeling
- correlation of auth tokens from login response
- parameterized CSV test data
- read-heavy and write-heavy workflow coverage
- mixed user journey simulation
- practical performance reporting and bottleneck discussion
- clear business communication of performance risks

---

## High-Level Architecture

```text
Virtual Users (JMeter)
        |
        v
 Merchant Payments Ops Portal (Simulated)
        |
        v
 API Gateway / Auth Layer
        |
        +----> Session / Token Service
        |
        +----> Search / Inquiry Service
        |
        +----> Batch / Queue Update Service
        |
        +----> Reporting / Reconciliation Service
        |
        +----> Database / Storage Layer
```

---

## Performance Risks Covered

### Authentication
- login spikes
- token generation latency
- session bottlenecks during concurrent sign-ins

### Inquiry / Search
- slow search under concurrent usage
- query latency growth
- payload and pagination overhead

### Write Transactions
- slow updates
- concurrency effects
- lock or persistence style bottlenecks

### Reporting / Reconciliation
- long-running export-style requests
- timeout risks
- degraded performance during peak usage

### Mixed Workloads
- interaction between reads, writes, and export-style traffic
- performance degradation under realistic usage mix
- stability and recovery behavior

---

## Test Objectives

1. validate whether the simulated platform can handle expected concurrent usage
2. measure response time for critical workflows
3. identify likely bottlenecks under peak and abnormal load
4. demonstrate token handling and realistic request chaining in JMeter
5. present a recruiter-friendly example of performance testing with business context

---

## Included JMeter Test Plans

### 1. `login-load-test.jmx`
Focus:
- concurrent login requests
- token extraction from response
- auth success validation

### 2. `dashboard-load-test.jmx`
Focus:
- authenticated dashboard-style reads
- user/session context retrieval
- steady-state response times

### 3. `search-load-test.jmx`
Focus:
- search-style traffic
- varied search terms from CSV
- concurrent inquiry load

### 4. `create-update-load-test.jmx`
Focus:
- batch or queue style update traffic
- write-heavy requests
- payload variation

### 5. `report-export-test.jmx`
Focus:
- export / reconciliation-style read load
- heavier response timing
- timeout-risk discussion

### 6. `end-to-end-mixed-workflow.jmx`
Focus:
- login → dashboard → search → update → report flow
- token reuse
- realistic mixed business transactions

---

## Key Metrics Captured

- average response time
- median response time
- p90 / p95 response time
- throughput
- error rate
- transaction rate
- latency by business action
- pass/fail against example SLAs

---

## Example SLA Targets

These are sample portfolio targets only:

- login: p95 < 2.0 sec
- dashboard: p95 < 1.5 sec
- search: p95 < 2.5 sec
- batch update: p95 < 3.0 sec
- export-style request: p95 < 5.0 sec

---

## Suggested Repo Talking Point for Recruiters

> This portfolio demonstrates how I structure JMeter performance testing around realistic business workflows rather than isolated API hits. I used a public demo API for safe runnable examples, then framed the suite as a merchant payments operations SaaS simulation to show how I think about auth, inquiry, write-heavy actions, reconciliation-style reads, concurrency, and bottleneck analysis in transaction-heavy systems.

---

## How to run

Example:

```bash
jmeter -n -t jmeter/login-load-test.jmx -l results/login-results.jtl -e -o results/login-dashboard
```

More examples are in:
- `scripts/run-jmeter-examples.txt`

---

## Important notes

- This is a **personal QA portfolio / simulation**
- The business context is **fintech-inspired**
- The public API target is **DummyJSON**
- Some business labels such as “transaction search” or “reconciliation export” are **testing analogies**, not claims about the public API itself

---

## Disclaimer

This project is for learning, demonstration, and recruiter portfolio use only.

It does **not** contain any employer-confidential systems, endpoints, payloads, or production data.
