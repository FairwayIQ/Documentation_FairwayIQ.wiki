Summary

This document describes two Redis ElastiCache updates applied in May 2025 to improve security and performance across environments.

Applied Updates

1. elasticache-april-patch-update-202504

Type: Security Update

Apply date: May 2025

Status: Successfully applied

Purpose: Fixes multiple critical CVEs in Redis OSS.

CVEs addressed:

CVE-2022-24834

CVE-2022-35977

CVE-2022-36021

CVE-2022-24735

CVE-2022-24736

Impact: No downtime. Automatically applied without affecting Redis availability.

2. elasticache-20250507-intel

Type: Engine Performance Update (Intel)

Apply-by date: June 20, 2025

Status: In progress / pending (some clusters)

Purpose:

Performance optimization for Redis OSS on Intel-based instance types

Enhancements for TLS-enabled connections

Compatibility for newer EC2 types (e.g., C7gn)

Bug fixes and improved memory stability

Impact: No expected downtime. Update is rolling and safe for production clusters.

Known Issues

Update may fail if another patch is in progress.

Example: UpdateInProgress error if a previous patch is still applying.

Legacy instance types (e.g., t2.small) may block updates.

Solution: Modify instance type to a supported type (e.g., t3.small).

Recommendations

Always monitor Redis cluster status before and after applying updates.

Prefer applying updates during low-traffic windows.

Review retry and timeout logic in Redis clients (especially if used in WebSocket / pub-sub flows).

Updated by: DevOps TeamDate: May 2025

