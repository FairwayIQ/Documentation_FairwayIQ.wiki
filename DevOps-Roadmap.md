
# 📘 DevOps Roadmap 2025

_Updated: 2025-03-25_

---

## 📊 Summary Table: Global Tasks & Time Estimates

| Global Task                                      | Description                                                   | Progress | Est. Time Remaining      |
|--------------------------------------------------|---------------------------------------------------------------|----------|--------------------------|
| Infrastructure Audit & Cost Optimization         | Audit of resources, cost-saving initiatives                   | 70%      | ~1.5–2.5 months          |
| System Load Readiness & Stress Testing           | Preparing infra for heavy load, scaling, stress testing       | 50%      | ~2–5 months              |
| API Timeout Optimization                         | Fine-tune timeouts to ensure stability and performance        | 65%      | ~1.5 months              |
| Memory Leak Elimination in Socket.IO             | Profiling, fixing memory leaks under load                     | 100%     | ✅ Completed             |
| Security Hardening & Compliance Implementation   | Audit + hardening IAM, containers, policies, and CI/CD flows  | 0%       | ~2–3 months (planned Q2) |

##   Short Summary

We’ve already discovered and fixed multiple critical stability and performance issues (e.g., memory leaks in Socket.IO, suboptimal Redis configurations, RDS overprovisioning).  
To date, we’ve identified and resolved **5+ major issues** and are continuing to address **at least 6 more high-priority areas**.

We’ve also achieved a **~50% AWS cost reduction**, with further cost-saving opportunities underway.  
In parallel, a long-term plan for monitoring, scalability, and CI/CD robustness is in progress.

  **Note:** Time estimates listed in the table below are **approximate** and may change depending on priorities, external blockers, or integration dependencies.  
New tasks may arise during ongoing audits and especially after full-scale **load & stress testing** is completed.

  For a detailed breakdown and full roadmap, please refer to the sections below. 

---

##   Post-Stress Testing Expectations

> After completing the planned stress tests, we anticipate the discovery of new areas for optimization:
- Memory or autoscaling tuning
- Redis/Kafka/RDS configuration improvements
- Latency bottlenecks under sustained pressure
- Additional caching, queuing, retry logic enhancements

---

##   Long-term Operations & Support Vision

Once the major roadmap is completed:

-   Estimated DevOps maintenance time: **~5–8 hours/week**
- Includes:
  - Regular cost & performance audits
  - Incident response and log review
  - CI/CD health checks and updates
  - Dependency and config maintenance
  - SLA/SLO observability follow-up

---

## 1. Infrastructure Audit & Cost Optimization

**Goal:** Review all cloud infrastructure, identify overprovisioning, and implement cost-saving strategies.

###   Completed:
- EBS snapshot audit in **Stage** environment
- RDS instance type downgrade (e.g. to `db.m7i.xlarge`)
- Disabled Multi-AZ standby for RDS (after risk assessment)
- Deleted unused backups and reduced snapshot retention period
- Shutdown unused OpenVPN instances
- Closed Datadog subscription to reduce billing
- Jenkins decommissioning plan started (will reduce EC2 usage)
- **Achieved ~55% reduction in monthly AWS costs**  
  *(from ~$7.3K in Dec 2024 to ~$3.2K in Mar 2025, based on AWS Cost Explorer data)*

###   Pending:
- EBS snapshot cleanup in **Prod**
- Configure Data Lifecycle Manager to create a weekly snapshot and automatically delete previous snapshots
- Jenkins instance decommission after full CI/CD migration
- Review underutilized EC2 instances and downsize or stop if possible
- Reevaluate Redis instance size and performance thresholds
- Audit and convert EBS volumes from `gp2` to `gp3` where applicable
- Audit RDS backup retention settings and adjust for cost and need
- Analyze load balancer access logs for idle or low-traffic target groups
- Identify and remove unattached EBS volumes and orphaned ENIs
- Analyze S3 storage classes (e.g., move infrequent access data to Glacier)
- Use AWS Trusted Advisor / Cost Explorer for identifying further waste
- Explore Savings Plans or Reserved Instances for long-running services
- Automate tagging of resources for cost attribution and governance


---

## 2.   System Load Readiness & Stress Testing

**Goal:** Prepare infrastructure and services to handle high load by improving resilience, observability, and performance.

###   Completed:
- Set up full observability stack: **Prometheus, Grafana, Redis Exporter, Loki, Promtail**
- Integrated `socket.io-prometheus-v3` exporter
- Created dashboards for key services
- Configured alert thresholds for Redis memory usage
- Refactored Redis logging and slow log thresholds
- Upgraded Redis service and applied optimized parameter group
- Developed `[metrics.io](http://metrics.io/)` service for real-time latency tracking
- Migrated CI/CD from Jenkins → GitHub Actions for Socket.IO
- Enabled manual approval for production deploys

###   In Progress:
- Finalization of dashboards in Grafana (Redis, Socket.IO, RDS, Kafka)
- Slack alerting integration for high-latency events and Redis metrics
- Review of Kafka broker configuration and topic partitioning
- Investigation of Kafka auto-rebalancing and stream pressure limits
- Review Kafka/Zookeeper version — assess if upgrade is needed
- Kinesis stream performance analysis and retention policy tuning
- Load event tracing from Kafka → consumers → RDS → UI
- Enable enhanced monitoring for Kinesis and set CloudWatch alerts
- Monitoring memory usage in Redis, including eviction effectiveness
- Configure Redis slowlog threshold and alerting
- Review scalability options for Kafka (horizontal + partitioning strategy)
- Logging retention policy for Loki & Promtail setup in Stage & Prod
- Standardize logging formats (JSON logs) across all Node.js services
- Investigate log noise and suppress redundant non-critical entries
- Enable AWS X-Ray or OpenTelemetry for distributed tracing in API services
- Perform health checks and resource profiling on Node.js services under load
- Create staging/stress test runbook with expected metrics and response plans
- Evaluate use of autoscaling for ECS services with CPU/memory thresholds
- Optimize PostgreSQL RDS instance configuration:
  - [ ] Analyze slow queries with `pg_stat_statements`
  - [ ] Add GIST indexes for PostGIS (e.g. `ST_Intersects()` usage)
  - [ ] Adjust work_mem, shared_buffers, and effective_cache_size
  - [ ] Ensure query plans are properly cached and reused
  - [ ] Tune autovacuum settings for large tables
  - [ ] Confirm use of connection pooling (e.g., PgBouncer)

###  Planned Subtask: **Load Testing Cluster with Apache JMeter**

After completing monitoring and CI/CD setup, we will begin building a test cluster for load testing.

**Purpose:** Simulate high-load scenarios across real system paths (Socket.IO → Redis → Kafka → Kinesis → RDS).

**Tools:** Apache JMeter, Prometheus, Grafana, AWS CloudWatch, custom [metrics.io](http://metrics.io/)

**Steps:**
- [ ] Design test scenarios covering real user flows and message bursts
- [ ] Deploy Apache JMeter in isolated **Stage** environment
- [ ] Add JMeter exporters to stream metrics to Prometheus
- [ ] Configure JMeter listeners and reporting templates
- [ ] Parameterize test payloads using CSV/DataSet Config
- [ ] Use timers, thread groups, and ramp-up to simulate peak loads
- [ ] Monitor test runs in real-time via Grafana dashboards
- [ ] Define SLA/SLO goals for latency and error rate under stress
- [ ] Add alerts for CPU/RAM saturation or service failures during tests
- [ ] Document system thresholds, error patterns, and latency curves
- [ ] Analyze impact on downstream services (e.g., slow queries in RDS, Kafka lag)
- [ ] Identify bottlenecks and regression points in infrastructure
- [ ] Create automated test suite for periodic re-validation
- [ ] Integrate stress testing into pre-release checklist
- [ ] Share findings with dev team and create mitigation backlog

---

## 3.   API Timeout Optimization

**Goal:** Stabilize services and avoid request hang-ups by properly configuring timeouts.

###   In Progress:
- Developed internal `[metrics.io](http://metrics.io/)` service to track roundtrip timing
- Enabled timeout logging in Socket.IO and Redis bridges
- Evaluating timeouts for AWS API Gateway and backend services
- Planned implementation of fallback retry logic for failed timeouts

---

## 4.  Memory Leak Elimination in Socket.IO

**Goal:** Ensure long-term stability of the real-time messaging layer.

###   Completed:
- Built local test environment with Redis + Socket.IO
- Identified issues with socket lifecycle in Redis pub/sub
- Implemented metrics tracking & analyzed heap usage
- Fully resolved leak issues and validated under synthetic load

---

## 5.    Security Hardening & Compliance Implementation

**Goal:** Conduct a full audit of IAM, network policies, container security, and secrets management.

### Planned:
- IAM permission minimization and policy scanning
- Secrets rotation schedule via AWS Secrets Manager
- Container vulnerability scanning via ECR scan or Trivy
- Define least privilege rules for Redis and Kafka producers
- Ensure compliance with security standards (CIS Benchmarks, AWS Well-Architected Framework)
- Integrate automated security scanners into CI/CD pipelines:
  - [ ] OWASP ZAP (for API security testing)
  - [ ] DefectDojo (centralized vulnerability management)
- Enable automated vulnerability detection on pull request via GitHub Actions
- Configure secure deployment policies with code scanning and image validation
- Schedule regular audits and compliance checks across environments
- Scheduled for Q2 after system stabilization

---## Documentation Overview

To ensure clarity, transparency, and future scalability, we’ve created and maintain a detailed **DevOps documentation portal** in the **GitHub Wiki**.

### Key Wiki Sections:
- **Infrastructure Overview**
- **Infrastructure Pathway and Optimization Guide**
- **Services**
- **CI/CD Processes**
- **Monitoring and Logging**
- **OpenVPN**
- **Troubleshooting**
  - Socket.IO and Redis Latency Investigation
  - Redis Issues and Optimization Analysis
  - Redis Key TTL Analysis & Optimization
- **Test Environment Setup**
- **Updates**
  - Redis Upgrade: From 7.0.7 → 7.1.0
  - RDS Instance Downgrade Analysis
  - Socket.IO Update — `FAIRWAYiQ_SocketIO_Server`
  - Docker Image Updates (ECR)
- **Database Management**
  - RDS Postgres Recovery Guide
- **CI/CD Migration**
  - Jenkins → GitHub Actions
- **DevOps Roadmap 2025**

The documentation is regularly updated and serves as a reliable reference point for the current state of the infrastructure, DevOps processes, and completed improvements.  
It ensures smoother onboarding, quicker debugging, and better visibility for all stakeholders.

##    DevOps Goals for the Project
**Objective:** Define clear DevOps objectives that, once achieved, will ensure the infrastructure is stable, scalable, observable, and cost-efficient — with minimal manual intervention.

### Key Goals:
-  **High Availability & Stability**
-  **Scalability**
- **Observability**
-  **Load Testing & Bottleneck Elimination**
-  **Optimized Performance**
- **Security & Compliance**
- **Cost Efficiency**
-  **Robust CI/CD Pipeline**
-  **Reliable Documentation**

---