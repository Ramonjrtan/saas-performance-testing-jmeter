# Observations Template

## What slowed down first?

## At what concurrency did degradation begin?

## Which business action had the worst p95?
- login
- dashboard
- search
- batch update
- export-style request

## Did error rate increase before latency degraded?

## Was recovery observed after load reduction?

## What is the likely bottleneck layer?
- auth layer
- read/query layer
- update/write layer
- reporting/export layer
- network / external dependency
