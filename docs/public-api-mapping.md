# Public API Mapping for the FinTech Version

## Why this file exists

To keep this portfolio honest and recruiter-friendly, this file explains how the public demo API is being used.

I am **not** claiming that DummyJSON is a payments platform.

I am using it as a **safe public API target** to demonstrate:
- JMeter scripting
- login token correlation
- authenticated requests
- search-style traffic
- write/update traffic
- heavier export-style read traffic
- mixed end-to-end workflow design

## Endpoint Mapping

### 1. Login
- Public endpoint: `POST https://dummyjson.com/auth/login`
- Simulated business meaning: operator login to a merchant payments portal

### 2. Dashboard / session context
- Public endpoint: `GET https://dummyjson.com/auth/me`
- Simulated business meaning: dashboard or account summary retrieval after login

### 3. Search / inquiry
- Public endpoint: `GET https://dummyjson.com/products/search?q=${search_term}`
- Simulated business meaning: transaction, merchant, or work-item lookup

### 4. Batch / queue update
- Public endpoint: `PUT https://dummyjson.com/carts/${cart_id}`
- Simulated business meaning: queue, batch, or settlement work item update

### 5. Export / reconciliation style load
- Public endpoint: `GET https://dummyjson.com/products?limit=100&delay=1500`
- Simulated business meaning: heavier export or reconciliation-style read request

## Portfolio positioning advice

When talking about this repo, say:

> I used a public demo API so the examples are safe and shareable, but I intentionally designed the workload and documentation around fintech-style operational risks such as concurrent login spikes, inquiry traffic, write-heavy queue actions, and heavier export-style reads.
