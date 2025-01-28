**# RDS Instance Downgrade Analysis**

## **Overview**
This document outlines the analysis and cost optimization plan for our RDS instance downgrade in the staging environment. The goal is to reduce infrastructure costs while maintaining optimal performance.

## **Current Setup**
- **Instance Type:** `db.m7i.2xlarge`
- **Usage Environment:** Staging
- **Average CPU Utilization:** 30-40%
- **Memory Usage:** ~20GB free consistently
- **Database Load:** Low (~1-2 on average, with occasional peaks up to 4)
- **Disk Utilization:** No significant queue depth, EBS performance at 100%
- **Database Connections:** Stable at ~70-80 connections

## **Key Findings**
Based on the metrics collected, our current RDS instance is underutilized. The CPU usage, memory consumption, and disk performance indicate that we can safely downgrade to a smaller instance without negatively impacting the performance.

### **Metrics Breakdown**
| **Metric** | **Observation** | **Implication** |
|------------|----------------|-----------------|
| **CPU Utilization** | 30-40%, with occasional peaks above 40% | CPU is not over-utilized; potential for downgrade |
| **Freeable Memory** | ~20GB free consistently | Excessive unused memory; potential for downgrade |
| **DB Load** | ~1-2 average, peaks at 4 | Low database workload |
| **DB Load CPU** | ~1.5-2 | Low CPU load for database operations |
| **DB Load Non-CPU** | Peaks observed but generally low | No significant I/O bottlenecks |
| **Disk Queue Depth** | Mostly 0, occasional spikes | No disk performance issues |
| **Database Connections** | ~70-80 stable | No significant spikes in DB connections |

## **Optimization Plan**
### **Downgrade to a Smaller Instance**
- **Current Instance:** `db.m7i.2xlarge` (8 vCPUs, 32GB RAM)
- **New Instance:** `db.m7i.xlarge` (4 vCPUs, 16GB RAM)
- **Expected Benefits:** Lower cost while maintaining performance
- **Testing Plan:** Monitor metrics post-migration for 24-48 hours

### **Cost Savings Calculation**
| **Instance Type** | **vCPUs** | **RAM (GB)** | **Estimated Cost (per month)** |
|-----------------|----------|------------|--------------------------|
| **db.m7i.2xlarge** | 8 | 32 | ~$780 |
| **db.m7i.xlarge** | 4 | 16 | ~$390 |
| **Savings** | - | - | **~$390 per month (~50% cost reduction)** |

## **Conclusion**
By transitioning from `db.m7i.2xlarge` to `db.m7i.xlarge`, we expect to cut costs by approximately 50% while maintaining the necessary performance levels for the staging environment. This change is justified based on our RDS usage metrics, and we will monitor the impact post-downgrade.

## **Next Steps**
1. **Schedule downtime for instance downgrade**
2. **Modify RDS instance type**
3. **Monitor performance metrics post-change**
4. **Update stakeholders on cost savings and performance stability**

