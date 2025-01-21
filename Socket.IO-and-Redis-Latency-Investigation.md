# Socket.IO and Redis Latency Investigation

## Problem Statement
High latency observed in the communication between Socket.IO and Redis. The goal is to identify the source of the delay and optimize the overall performance.

## Steps Completed
1. Redis updated to **7.1.0** and instance type changed to **cache.t2.small**, resolving memory issues.
2. Latency metrics collected through logs.

## Next Steps
1. Integrate Prometheus for monitoring metrics.
2. Analyze collected data to identify potential bottlenecks.

## Subtopics
- [Monitoring and Debugging](Monitoring-and-Debugging)
- [Latency Metrics Analysis](Latency-Metrics-Analysis)
